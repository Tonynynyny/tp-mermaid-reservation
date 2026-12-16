# Échanges entre composants
## Question traitée et périmètre
Question : quel composant fait quoi et dans quel ordre pendant une réservation ?
Périmètre : une demande avec une réponse de paiement immédiate. Le stockage est un
service qui exécute `creerSiDisponible` en une seule opération.
```mermaid
sequenceDiagram
participant Client
participant Navigateur
participant API
participant Stockage
participant Paiement
Client->>Navigateur: saisit les dates
Navigateur->>API: envoie les dates
API->>API: controle les dates
alt dates invalides
API-->>Navigateur: dates a corriger
Navigateur-->>Client: message de correction
else dates valides
API->>Stockage: creerSiDisponible
alt indisponible
Stockage-->>API: indisponible
API-->>Navigateur: demande refusee
Navigateur-->>Client: logement indisponible
else disponible
Stockage-->>API: reservation EN_ATTENTE, dates bloquees
API->>Paiement: demande de paiement
alt paiement accepte
Paiement-->>API: accepte
API->>Stockage: enregistre CONFIRMEE
API-->>Navigateur: reservation confirmee
Navigateur-->>Client: confirmation
else paiement refuse
Paiement-->>API: refuse
API->>Stockage: enregistre REFUSEE et libere les dates
API-->>Navigateur: paiement refuse
Navigateur-->>Client: refus
end
end
end
```
## Responsabilités et justification
- **Client** : saisit les dates et lit le résultat.
- **Navigateur** : transmet à l'API et affiche. Ne parle jamais au stockage ni au paiement (R10).
- **API** : contrôle les dates (R01), demande `creerSiDisponible` (R02, R03), demande le
paiement seulement après la création (R04).
- **Stockage** : conserve les données et fait le contrôle de disponibilité et la création
en une seule opération (R03).
- **Paiement** : accepte ou refuse.
Ordre de persistance : dans les deux cas de paiement l'API fait d'abord enregistrer le
statut puis répond au navigateur (R04 et R05).
Différence avec le flowchart : le flowchart montre les décisions, la séquence montre
**qui** envoie quoi à **qui** et dans quel ordre.
## Vérification
- 5 participants exactement.
- Aucune flèche du navigateur vers le stockage ou le paiement.
- Aucun appel au paiement si les dates sont invalides ou le logement indisponible.
- 3 blocs `alt` fermés par 3 `end`.
- Règles couvertes : R01 à R05 et R10

Rendu vérifié dans l'aperçu VS Code et sur Github