# Cycle de vie d'une réservation
## Objet suivi et périmètre
Objet suivi : **une seule réservation**, de sa création à sa fin.

## Diagramme
```mermaid
stateDiagram-v2
[*] --> EN_ATTENTE: creation
EN_ATTENTE --> CONFIRMEE: paiement accepte
EN_ATTENTE --> REFUSEE: paiement refuse
EN_ATTENTE --> ANNULEE: abandon du client
EN_ATTENTE --> EXPIREE: 15 minutes sans issue
CONFIRMEE --> TERMINEE: fin du sejour
REFUSEE --> [*]
ANNULEE --> [*]
EXPIREE --> [*]
TERMINEE --> [*]
```
## Blocage et libération des dates
| État | Dates | Règle |
| --- | --- | --- |
| EN_ATTENTE | bloquées | R03 |
| CONFIRMEE | réservées | R04 |
| REFUSEE | libérées | R05 |
| ANNULEE | libérées | R06 |
| EXPIREE | libérées | R07 |
| TERMINEE | séjour fini | R08 |
Un état final ne veut pas dire que la réservation est effacée : elle reste enregistrée.
## Réponses aux questions
1. **« Vérifier les dates » n'est pas un état** : c'est une action faite avant la
création. La réservation n'existe pas encore.
2. **Une demande invalide n'est pas une réservation `REFUSEE`** : R01 et R02 disent
qu'aucune réservation n'est créée. `REFUSEE` sert seulement au refus du paiement (R05).
3. **Réessayer après un refus** : la réservation reste `REFUSEE`. Le client doit faire
une nouvelle réservation (R05).
## Vérification
- 6 états, départ à la création.
- Chaque transition a un événement.
- Aucune flèche ne sort de `REFUSEE`, `ANNULEE`, `EXPIREE` et `TERMINEE` (R08).
- Règles couvertes : R03 à R08.
Rendu vérifié dans l'aperçu VS Code et sur GitHub.