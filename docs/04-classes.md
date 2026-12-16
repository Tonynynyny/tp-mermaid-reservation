# Modèle métier
## Question traitée et périmètre
Question : Quels objets métier existent, quelles informations ont-ils et comment sont-ils reliés ?
Périmètre : objets métier seulement. Pas d'API, de navigateur ni de base de données.

## Diagramme
```mermaid
classDiagram
class Client {
+String identifiant
+String nom
}
class Logement {
+String identifiant
+String nom
}
class Reservation {
+String identifiant
+Date dateArrivee
+Date dateDepart
+String statut
+int montantCentimes
+confirmer()
+refuser()
+annuler()
+expirer()
+terminer()
}
class Paiement {
+String identifiant
+int montantCentimes
+String resultat
}
Client "1" --> "0..*" Reservation : effectue
Logement "1" --> "0..*" Reservation : concerne
Reservation "1" --> "0..1" Paiement : a
```
## Lecture des multiplicités
| Association | Sens 1 | Sens 2 |
| --- | --- | --- |
| Client — Reservation | Un client effectue 0 à plusieurs réservations. | Une réservation
a 1 seul client. |
| Logement — Reservation | Un logement a 0 à plusieurs réservations. | Une réservation
concerne 1 seul logement. |
| Reservation — Paiement | Une réservation a 0 ou 1 paiement. | Un paiement appartient à
1 seule réservation. |
C'est exactement R09.
## Préconditions des méthodes
| Méthode | Précondition | Résultat |
| --- | --- | --- |
| `confirmer()` | statut `EN_ATTENTE` et paiement accepté | `CONFIRMEE` |
| `refuser()` | statut `EN_ATTENTE` et paiement refusé | `REFUSEE`, dates libérées |
| `annuler()` | statut `EN_ATTENTE` et abandon du client | `ANNULEE`, dates libérées |
| `expirer()` | statut `EN_ATTENTE` et 15 minutes sans issue | `EXPIREE`, dates libérées
| `terminer()` | statut `CONFIRMEE` et séjour fini | `TERMINEE` |
Si la précondition n'est pas remplie, la méthode est refusée et le statut ne change pas.
## Justifications et limites
- **Statut et résultat sont différents** : le résultat du paiement vaut seulement accepté
ou refusé. Le statut de la réservation a six valeurs dont certaines sans paiement
(`ANNULEE`, `EXPIREE`).
- **Association et non composition** : rien dans le contrat ne dit qu'une réservation est supprimée avec son client ou son logement.
- **Limites** : les types sont simplifiés (`statut` et `resultat` en texte) ; `nom` est une proposition, le contrat ne l'impose pas.