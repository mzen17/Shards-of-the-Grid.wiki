# ER Diagram for Shards of the Grid

![ER Diagram](https://github.com/user-attachments/assets/4434e313-f316-4b42-945d-9b1d4409cbd1)

Below is the Entity-Relationship (ER) diagram for all the tables in the **Shards of the Grid** game. This diagram includes annotations for `has_many` and `belongs_to` relationships.

```plaintext
User
├── has_one Wallet
├── has_many ServerUsers
│   └── belongs_to Server
│       ├── has_many GridCells
│       │   ├── belongs_to Content (optional)
│       │   └── belongs_to Treasure (optional)
│       └── has_many Scores
├── has_many Inventories
│   └── belongs_to Item
│       ├── has_many Transactions
│       └── has_many Treasures
├── has_many Transactions
├── has_many Scores
├── has_many TreasureFinds
│   ├── belongs_to Treasure
│   │   └── belongs_to Item (optional)
│   └── belongs_to Server
└── has_many LeaderboardEntries
    └── belongs_to Leaderboard
