# Parcours de réservation
## Question traitée et périmètre
Question : comment un client passe de la saisie des dates à une réservation confirmée ou
refusée ?
Périmètre : parcours avec une réponse de paiement immédiate. L'abandon et l'expiration
sont traités dans le [diagramme d'états](03-etats.md).
## Diagramme
```mermaid
flowchart TD
A["Saisir logement et dates"] --> B{"Depart apres arrivee ?"}
B -->|Non| C["Demander de corriger les dates"]
C --> A
B -->|Oui| D{"Logement disponible ?"}
D -->|Non| E["Demande refusee, rien n'est cree"]
D -->|Oui| F["Reservation EN_ATTENTE, dates bloquees"]
F --> G{"Paiement accepte ?"}
G -->|Oui| H["Reservation CONFIRMEE"]
H --> I["Afficher la confirmation"]
G -->|Non| J["Reservation REFUSEE"]
J --> K["Liberer les dates"]
```
## Lecture et justification
La confirmation n'arrive qu'après trois contrôles : dates valides, logement disponible,
paiement accepté.
Des dates invalides renvoient à la saisie, sans rien créer (R01).
Un logement indisponible arrête tout, sans réservation ni paiement (R02).
Le contrôle de disponibilité et la création forment une seule opération
`creerSiDisponible` (R03).
La réservation est d'abord `EN_ATTENTE`, puis `CONFIRMEE` seulement si le paiement est
accepté (R04).
Un paiement refusé donne `REFUSEE` et libère les dates (R05).
Règles couvertes : R01 à R05.
## Vérification
| Client | Chemin | Résultat |
| --- | --- | --- |
| Dates invalides | A, B (Non), C, retour à A | Aucune réservation |
| Logement indisponible | A, B (Oui), D (Non), E | Demande refusée, aucun paiement |
| Paiement accepté | A, B (Oui), D (Oui), F, G (Oui), H, I | Réservation confirmée |
| Paiement refusé | A, B (Oui), D (Oui), F, G (Non), J, K | Réservation refusée, dates
libérées |
Depuis un refus, on ne peut pas atteindre la confirmation : aucune flèche ne va de J ou K
vers H.
Rendu vérifié dans l'aperçu VS Code et sur GitHub.