# Database conception
| users |
|---| 
| id (INT) |
| name (VARCHAR(255)) |
| email (VARCHAR(255)) |
| password (VARCHAR(255)) |

| toDonts |
|---|
| id (UUID) |
| ownerId (INT) |
| name (VARCHAR(255)) |
| description (TEXT) |
| publicationDate (TIMESTAMP) |
| closeDate (TIMESTAMP) |
| visibility(TINYINT) |
| rewards (TEXT) |

| todontParticipants |
|---|
| toDontId (INT) |
| userId (INT) |
| dateJoined (TIMESTAMP) |
| dateFailed (TIMESTAMP)|

| comments |
|---|
| id (INT) |
| toDontId (INT) |
| userId (INT) |
| date (TIMESTAMP) |
| content (TEXT) |

| todontModerators |
|---|
| todontID |
| userID |