# Vérifications, cohérence et revue
## Fiche de découverte
Exemple du sujet modifié : texte de `A` changé et étape `E` ajoutée sur la branche Oui.
`LR` a été essayé, mais le dessin devient trop large : `TD` est gardé.
```mermaid
flowchart TD
A["Lire la demande du client"] --> B{"Demande complete ?"}
B -->|Oui| C["Examiner la demande"]
C --> E["Enregistrer la demande"]
B -->|Non| D["Demander des precisions"]
```
## Questions de découverte
1. **Identifiant et libellé** : `A` est l'identifiant utilisé dans les flèches et non affiché. `Lire la demande` est le texte affiché.
2. **Source et capture** : le texte source se modifie et se compare avec Git alors qu'une capture d'écran non.
3. **Syntaxe et métier** : une faute de syntaxe empêche l'affichage. Une faute métier s'affiche mais contredit les règles (ex. : paiement refusé qui mène à
`CONFIRMEE`).

## Diagnostics et corrections
### A. Erreur de syntaxe
Code initial :
```text
flowchart TD
A["Saisir les dates"] --> B{"Dates valides ?"
B -->|Oui| C["Continuer"]
```
Diagnostic : l'accolade fermante `}` manque après `"Dates valides ?"`.
Correction :
```mermaid
flowchart TD
A["Saisir les dates"] --> B{"Dates valides ?"}
B -->|Oui| C["Continuer"]
```
Justification : on ajoute seulement l'accolade sans ajouter de règle métier.
### B. Erreur métier
Code initial :
```text
stateDiagram-v2
[*] --> EN_ATTENTE
EN_ATTENTE --> CONFIRMEE: paiement refuse
CONFIRMEE --> TERMINEE: fin du sejour
TERMINEE --> [*]
```
Diagnostic : un paiement refusé mène à `CONFIRMEE` -> ça contredit R05.
Correction :
```mermaid
stateDiagram-v2
[*] --> EN_ATTENTE
EN_ATTENTE --> CONFIRMEE: paiement accepte
EN_ATTENTE --> REFUSEE: paiement refuse
CONFIRMEE --> TERMINEE: fin du sejour
REFUSEE --> [*]
TERMINEE --> [*]
```
Justification : un paiement refusé mène à `REFUSEE` (R05). Ce fragment n'est pas complet.
### C. Multiplicité incorrecte
Code initial :
```text
classDiagram
Client "0..*" --> "1" Reservation : effectue
```
Diagnostic : lu en phrases, « un client a une seule réservation » et « une réservation a
plusieurs clients ». C'est inversé.
Correction :
```mermaid
classDiagram
Client "1" --> "0..*" Reservation : effectue
```
Justification : un client a 0 à plusieurs réservations, une réservation a un seul client (R09).
## Scénarios de vérification
Ce sont des scénarios préparés pour des tests futurs.
| ID | Règle | Précondition et entrée ou événement | Résultat observable attendu | Diagramme |
| --- | --- | --- | --- | --- |
| T01 | R01 | Arrivée et départ le 10/03/2027 | Message de correction, aucune réservation
| Parcours, séquence |
| T02 | R01 | Arrivée 15/03/2027, départ 10/03/2027 | Message de correction, aucune
réservation | Parcours, séquence |
| T03 | R02 | Logement déjà réservé sur ces dates | Demande refusée, aucun paiement |
Parcours, séquence |
| T04 | R03, R04 | Logement libre, paiement accepté | `EN_ATTENTE` puis `CONFIRMEE`,
confirmation affichée | Tous |
| T05 | R05 | Réservation `EN_ATTENTE`, paiement refusé | `REFUSEE`, dates libérées |
Tous |
| T06 | R06 | Réservation `EN_ATTENTE`, le client abandonne | `ANNULEE`, dates libérées |
États, classes |
| T07 | R07 | Réservation `EN_ATTENTE`, 15 min sans issue | `EXPIREE`, dates libérées |
États, classes |
| T08 | R08 | Réservation `CONFIRMEE`, fin du séjour | `TERMINEE` | États, classes |
| T09 | R08 | Réservation `REFUSEE`, on tente de confirmer | Refusé, reste `REFUSEE` |
États, classes |
| T10 | R05 | Réservation `REFUSEE`, le client réessaie | Nouvelle réservation créée,
l'ancienne reste `REFUSEE` | États |
| T11 | R06 | Réservation `CONFIRMEE`, le client veut annuler | Refusé (hors périmètre),
reste `CONFIRMEE` | États, classes |
| T12 | R10 | Toute demande | Le navigateur ne parle qu'à l'API | Séquence |
## Traçabilité
| Règle | Emplacement et couverture | Scénario |
| --- | --- | --- |
| R01 | Parcours (décision dates), séquence (`alt dates invalides`) | T01, T02 |
| R02 | Parcours (décision disponible), séquence (`alt indisponible`) | T03 |
| R03 | Parcours, séquence (`creerSiDisponible`), états (création) | T04 |
| R04 | Parcours, séquence, états, classes (`confirmer()`) | T04 |
| R05 | Parcours, séquence, états, classes (`refuser()`) | T05, T10 |
| R06 | États, classes (`annuler()`) ; pas dans le parcours, limite indiquée | T06, T11 |
| R07 | États, classes (`expirer()`) ; pas dans le parcours, limite indiquée | T07 |
| R08 | États (fins), classes (`terminer()`) | T08, T09 |
| R09 | Classes (multiplicités), correction C | Lecture des multiplicités |
| R10 | Séquence (5 participants) | T12 |
## Revue
Relecteur : auto-revue (pas de binôme disponible).
| Élément | Contenu |
| --- | --- |
| Emplacement | `03-etats.md`, état `REFUSEE` |
| Observation | On pourrait vouloir un nouveau paiement sur une réservation `REFUSEE`. |
| Raison | R04 : un seul paiement par réservation. R05 : réessayer demande une nouvelle
réservation. |
| Proposition | Ajouter `REFUSEE --> EN_ATTENTE`. |
| Décision | Non retenue, car contraire à R04, R05 et R08. Le scénario T10 a été ajouté.
|
| Nouvelle vérification | Aucun état final n'a de flèche sortante. |
## Aides utilisées
Documentation Mermaid, Le sujet et aide d'une IA (Claude) pour des explications précise et la mise en forme.