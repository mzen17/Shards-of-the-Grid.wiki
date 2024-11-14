Below is the Entity-Relationship (ER) diagram for all the tables in the **Shards of the Grid** game. This diagram illustrates the relationships between the different models in the application.

```mermaid
erDiagram
    USERS ||--|{ WALLETS : has_one
    USERS ||--o{ SERVER_USERS : has_many
    SERVER_USERS }o--|| SERVERS : belongs_to
    SERVERS ||--o{ GRID_CELLS : has_many
    GRID_CELLS }o--|| CONTENTS : belongs_to
    GRID_CELLS }o--|| TREASURES : belongs_to
    TREASURES ||--o{ TREASURE_FINDS : has_many
    TREASURE_FINDS }o--|| USERS : belongs_to
    TREASURE_FINDS }o--|| TREASURES : belongs_to
    TREASURE_FINDS }o--|| SERVERS : belongs_to
    USERS ||--o{ INVENTORIES : has_many
    INVENTORIES }o--|| ITEMS : belongs_to
    ITEMS ||--o{ TRANSACTIONS : has_many
    USERS ||--o{ TRANSACTIONS : has_many
    TRANSACTIONS }o--|| ITEMS : belongs_to
    USERS ||--o{ SCORES : has_many
    SCORES }o--|| SERVERS : belongs_to
    USERS ||--o{ LEADERBOARD_ENTRIES : has_many
    LEADERBOARD_ENTRIES }o--|| LEADERBOARDS : belongs_to
    LEADERBOARDS ||--o{ LEADERBOARD_ENTRIES : has_many
    SERVERS ||--o{ SCORES : has_many
    SERVERS ||--o{ SERVER_USERS : has_many
    ITEMS ||--o{ TREASURES : has_many


**Notes**

* **USERS** is the central entity associated with multiple tables.
* Relationships are labeled to indicate the nature of the association (e.g., `has_many`, `belongs_to`).
* Use this diagram to understand how different models interact within the application.


### How to Use the Diagram

- **GitHub Wiki Support:** Ensure that your GitHub wiki has Mermaid support enabled. GitHub wikis support Mermaid diagrams by default.
- **Visualization:** The diagram will render visually in the wiki, allowing you to see the entities and their relationships.
- **Understanding Relationships:**
  - **Lines and Symbols:**
    - `||--|{` denotes a one-to-one relationship.
    - `||--o{` denotes a one-to-many relationship.
    - `{` and `}` represent cardinality at each end.
  - **Labels:** The labels like `has_many` and `belongs_to` indicate the nature of the association.

---

### Additional Resources

- **Mermaid Documentation:** [Mermaid Official Website](https://mermaid-js.github.io/mermaid/#/)
- **GitHub Mermaid Support:** [About writing and formatting on GitHub](https://docs.github.com/en/github/writing-on-github/working-with-advanced-formatting/creating-diagrams)


