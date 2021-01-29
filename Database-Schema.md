https://drawsql.app/app-academy-17/diagrams/returntrue/embed

## 1. Users
| Column | Type | Details |
|--------|------|---------|
|id      |serial|PK       |
|username|string(50)|not null|
|email|string(255)|not null|
|hashedPassword|binary|not null|
- One-to-one relationship association with "Profiles" table
- One-to-many relationship association with "Requests" table
- Many-to-many relationship association with "Interests" table through "usersInterests"
- One-to-many relationship association with "Dialogues" table as "user1"
- One-to-many relationship association with "Dialogues" table as "user2"

## 2. Profile
| Column | Type | Details |
|--------|------|---------|
|id      |serial|PK       |
|userId| integer|FK "Users"|
|firstName|string(50)||
|lastName|string(50)||
|image|base 64||
|bio|string(2000)||
|locationId|integer|FK "Locations"|
|inPerson|boolean||
|level|integer||
|frequencyId|integer|FK "Frequencies"|
|projectInterest|boolean|default=false|
|mentor|boolean|default=false|
- One-to-one relationship association with "Users" table
- One-to-many relationship association with "Locations" table
- One-to-many relationship association with "Frequencies" table

## 3. Locations
| Column | Type | Details |
|--------|------|---------|
|id      |serial|PK       |
|stateId|integer|FK "States", not null|
|city|string(50)|not null|
- One-to-many relationship association with "Profiles" table
- One-to-many relationship association with "States" table

## 4. States (pre-seeded)
| Column | Type | Details |
|--------|------|---------|
|id      |serial|PK       |
|state|string(20)|not null|
|abbr|string(2)|not null|
- One-to-many relationship association with "Locations" table

## 5. Frequencies (pre-seeded)
| Column | Type | Details |
|--------|------|---------|
|id      |serial|PK       |
|type|string(255)|not nul|
- One-to-many relationship association with "Profile" table

## 6. Requests
| Column | Type | Details |
|--------|------|---------|
|id      |serial|PK       |
|userId| integer|FK "Users"|
|active|boolean|default=true|
- One-to-many relationship association with "Users" table
- One-to-many relationship association with "Answers" table

## 7. Questions (pre-seeded)
| Column | Type | Details |
|--------|------|---------|
|id      |serial|PK       |
|question|string(255)|not null|
|options|string(2000)||
|questionType|integer||
|weight|integer||
- One-to-many relationship association with "Answers" table

## 8. Interests
| Column | Type | Details |
|--------|------|---------|
|id      |serial|PK       |
|interest|string(50)|not null|
- Many-to-many relationship association with "Users" table through "usersInterests"

## 9. Languages (pre-seeded)
| Column | Type | Details |
|--------|------|---------|
|id      |serial|PK       |
|type|string(50)|not null|
- Many-to-many relationship association with "Profile" table through "usersLanguages"

## 10. Dialogues
| Column | Type | Details |
|--------|------|---------|
|id      |serial|PK       |
|user1| integer|FK "Users"|
|user2| integer|FK "Users"|
- One-to-many relationship association with "Dialogues" table as "user1"
- One-to-many relationship association with "Dialogues" table as "user2"

## 11. Messages
| Column | Type | Details |
|--------|------|---------|
|id      |serial|PK       |
|dialogueId| integer|FK "Dialogues"|
|message|string(2000)|not null|
|isRead|boolean|default=false|
- One-to-many relationship association with "Dialogues" table