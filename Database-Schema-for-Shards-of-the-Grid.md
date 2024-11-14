Welcome to the database schema documentation for **Shards of the Grid**, an immersive multiplayer online role-playing game built with Ruby on Rails. This page details all the models, their schemas, associations, and notes to help developers understand and work with the game's backend.

---

## Table of Contents

- [User Model](#user-model)
- [Wallet Model](#wallet-model)
- [Transaction Model](#transaction-model)
- [Item Model](#item-model)
- [Inventory Model](#inventory-model)
- [Server Model](#server-model)
- [ServerUser Model](#serveruser-model)
- [GridCell Model](#gridcell-model)
- [Content Model](#content-model)
- [Treasure Model](#treasure-model)
- [TreasureFind Model](#treasurefind-model)
- [Score Model](#score-model)
- [Leaderboard Model](#leaderboard-model)
- [LeaderboardEntry Model](#leaderboardentry-model)
- [Associations Summary](#associations-summary)
- [Notes and Next Steps](#notes-and-next-steps)

---

## User Model

**Table Name:** `users`

### Schema

| Column                  | Type       | Constraints                             |
|-------------------------|------------|-----------------------------------------|
| `id`                    | `integer`  | Primary key                             |
| `username`              | `string`   | `null: false`, `unique: true`           |
| `email`                 | `string`   | `null: false`, `unique: true`           |
| `encrypted_password`    | `string`   | `null: false` (managed by Devise)       |
| `reset_password_token`  | `string`   | `unique: true` (managed by Devise)      |
| `reset_password_sent_at`| `datetime` | (managed by Devise)                     |
| `remember_created_at`   | `datetime` | (managed by Devise)                     |
| `created_at`            | `datetime` |                                         |
| `updated_at`            | `datetime` |                                         |

### Associations

- `has_one :wallet, dependent: :destroy`
- `has_many :server_users, dependent: :destroy`
- `has_many :servers, through: :server_users`
- `has_many :transactions, dependent: :destroy`
- `has_many :inventories, dependent: :destroy`
- `has_many :items, through: :inventories`
- `has_many :scores, dependent: :destroy`
- `has_many :treasure_finds, dependent: :destroy`
- `has_many :leaderboard_entries, dependent: :destroy`
- `has_many :leaderboards, through: :leaderboard_entries`

### Notes

- **Authentication:**
  - User authentication is managed by Devise, ensuring secure login and session handling.
- **Validations:**
  - `username`: Must be present and unique.
  - `email`: Must be present and unique.
- **Security:**
  - Passwords are securely hashed using bcrypt through Devise.

---

## Wallet Model

**Table Name:** `wallets`

### Schema

| Column      | Type       | Constraints                                       |
|-------------|------------|---------------------------------------------------|
| `id`        | `integer`  | Primary key                                       |
| `user_id`   | `integer`  | `null: false`, `foreign_key: true`, `unique: true`|
| `balance`   | `decimal`  | `precision: 10, scale: 2`, `default: 0.0`, `null: false` |
| `created_at`| `datetime` |                                                   |
| `updated_at`| `datetime` |                                                   |

### Associations

- `belongs_to :user`

### Notes

- Manages the user's in-game currency (Shards).
- Uses `decimal` for accurate currency representation.

---

## Transaction Model

**Table Name:** `transactions`

### Schema

| Column           | Type       | Constraints                                     |
|------------------|------------|-------------------------------------------------|
| `id`             | `integer`  | Primary key                                     |
| `user_id`        | `integer`  | `null: false`, `foreign_key: true`              |
| `transaction_type`| `string`  | `null: false` (e.g., 'purchase', 'earn')        |
| `amount`         | `decimal`  | `precision: 10, scale: 2`, `null: false`        |
| `currency`       | `string`   | `null: true` (e.g., 'USD', 'CAD')               |
| `payment_method` | `string`   | `null: true` (e.g., 'credit_card')              |
| `item_id`        | `integer`  | `null: true`, `foreign_key: true`               |
| `quantity`       | `integer`  | `null: true`                                    |
| `description`    | `text`     | `null: true`                                    |
| `created_at`     | `datetime` |                                                 |
| `updated_at`     | `datetime` |                                                 |

### Associations

- `belongs_to :user`
- `belongs_to :item, optional: true`

### Notes

- Records detailed transaction information.
- Supports mock payment methods and currency conversion.

---

## Item Model

**Table Name:** `items`

### Schema

| Column          | Type       | Constraints                                 |
|-----------------|------------|---------------------------------------------|
| `id`            | `integer`  | Primary key                                 |
| `name`          | `string`   | `null: false`                               |
| `description`   | `text`     | `null: true`                                |
| `price`         | `decimal`  | `precision: 10, scale: 2`, `null: false`    |
| `category`      | `string`   | `null: false` (e.g., 'weapon', 'potion')    |
| `required_level`| `integer`  | `null: false`, `default: 1`                 |
| `created_at`    | `datetime` |                                             |
| `updated_at`    | `datetime` |                                             |

### Associations

- `has_many :inventories`
- `has_many :users, through: :inventories`
- `has_many :transactions`
- `has_many :treasures`
- `has_many :item_effects`

### Notes

- `category` helps classify items.
- `required_level` restricts item access based on player level.

---

## Inventory Model

**Table Name:** `inventories`

### Schema

| Column     | Type       | Constraints                        |
|------------|------------|------------------------------------|
| `id`       | `integer`  | Primary key                        |
| `user_id`  | `integer`  | `null: false`, `foreign_key: true` |
| `item_id`  | `integer`  | `null: false`, `foreign_key: true` |
| `quantity` | `integer`  | `default: 1`, `null: false`        |
| `created_at`| `datetime`|                                    |
| `updated_at`| `datetime`|                                    |

### Associations

- `belongs_to :user`
- `belongs_to :item`

---

## Server Model

**Table Name:** `servers`

### Schema

| Column       | Type       | Constraints                        |
|--------------|------------|------------------------------------|
| `id`         | `integer`  | Primary key                        |
| `name`       | `string`   | `null: false`                      |
| `max_players`| `integer`  | `default: 10`, `null: false`       |
| `created_by` | `integer`  | `null: false`, `foreign_key: true` |
| `created_at` | `datetime` |                                    |
| `updated_at` | `datetime` |                                    |

### Associations

- `belongs_to :creator, class_name: 'User', foreign_key: 'created_by'`
- `has_many :server_users`
- `has_many :users, through: :server_users`
- `has_many :grid_cells`
- `has_many :scores`

---

## ServerUser Model

**Table Name:** `server_users`

### Schema

| Column               | Type       | Constraints                        |
|----------------------|------------|------------------------------------|
| `id`                 | `integer`  | Primary key                        |
| `user_id`            | `integer`  | `null: false`, `foreign_key: true` |
| `server_id`          | `integer`  | `null: false`, `foreign_key: true` |
| `current_position_x` | `integer`  | `default: 0`, `null: false`        |
| `current_position_y` | `integer`  | `default: 0`, `null: false`        |
| `created_at`         | `datetime` |                                    |
| `updated_at`         | `datetime` |                                    |

### Associations

- `belongs_to :user`
- `belongs_to :server`
- `has_one :score`

### Notes

- Tracks user positions within servers.

---

## GridCell Model

**Table Name:** `grid_cells`

### Schema

| Column        | Type       | Constraints                        |
|---------------|------------|------------------------------------|
| `id`          | `integer`  | Primary key                        |
| `server_id`   | `integer`  | `null: false`, `foreign_key: true` |
| `x`           | `integer`  | `null: false`                      |
| `y`           | `integer`  | `null: false`                      |
| `content_id`  | `integer`  | `null: true`, `foreign_key: true`  |
| `treasure_id` | `integer`  | `null: true`, `foreign_key: true`  |
| `created_at`  | `datetime` |                                    |
| `updated_at`  | `datetime` |                                    |

### Associations

- `belongs_to :server`
- `belongs_to :content, optional: true`
- `belongs_to :treasure, optional: true`

### Notes

- Unique per server coordinate (`server_id`, `x`, `y`).

---

## Content Model

**Table Name:** `contents`

### Schema

| Column       | Type       | Constraints    |
|--------------|------------|----------------|
| `id`         | `integer`  | Primary key    |
| `story_text` | `text`     | `null: false`  |
| `image_url`  | `string`   | `null: true`   |
| `created_at` | `datetime` |                |
| `updated_at` | `datetime` |                |

### Associations

- `has_many :grid_cells`

---

## Treasure Model

**Table Name:** `treasures`

### Schema

| Column           | Type       | Constraints                        |
|------------------|------------|------------------------------------|
| `id`             | `integer`  | Primary key                        |
| `name`           | `string`   | `null: false`                      |
| `description`    | `text`     | `null: true`                       |
| `points`         | `integer`  | `null: false`                      |
| `item_id`        | `integer`  | `null: true`, `foreign_key: true`  |
| `unlock_criteria`| `string`   | `null: true`                       |
| `created_at`     | `datetime` |                                    |
| `updated_at`     | `datetime` |                                    |

### Associations

- `has_many :grid_cells`
- `belongs_to :item, optional: true`
- `has_many :treasure_finds`

### Notes

- Represents hidden treasures on the grid.

---

## TreasureFind Model

**Table Name:** `treasure_finds`

### Schema

| Column        | Type       | Constraints                        |
|---------------|------------|------------------------------------|
| `id`          | `integer`  | Primary key                        |
| `user_id`     | `integer`  | `null: false`, `foreign_key: true` |
| `treasure_id` | `integer`  | `null: false`, `foreign_key: true` |
| `server_id`   | `integer`  | `null: false`, `foreign_key: true` |
| `found_at`    | `datetime` | `null: false`                      |
| `created_at`  | `datetime` |                                    |
| `updated_at`  | `datetime` |                                    |

### Associations

- `belongs_to :user`
- `belongs_to :treasure`
- `belongs_to :server`

### Notes

- Tracks when a user finds a treasure.

---

## Score Model

**Table Name:** `scores`

### Schema

| Column      | Type       | Constraints                        |
|-------------|------------|------------------------------------|
| `id`        | `integer`  | Primary key                        |
| `user_id`   | `integer`  | `null: false`, `foreign_key: true` |
| `server_id` | `integer`  | `null: false`, `foreign_key: true` |
| `points`    | `integer`  | `default: 0`, `null: false`        |
| `level`     | `integer`  | `default: 1`, `null: false`        |
| `created_at`| `datetime` |                                    |
| `updated_at`| `datetime` |                                    |

### Associations

- `belongs_to :user`
- `belongs_to :server`

### Notes

- Manages user scores and levels per server.

---

## Leaderboard Model

**Table Name:** `leaderboards`

### Schema

| Column      | Type       | Constraints                        |
|-------------|------------|------------------------------------|
| `id`        | `integer`  | Primary key                        |
| `name`      | `string`   | `null: false`                      |
| `scope`     | `string`   | `null: false` (e.g., 'global')     |
| `server_id` | `integer`  | `null: true`, `foreign_key: true`  |
| `created_at`| `datetime` |                                    |
| `updated_at`| `datetime` |                                    |

### Associations

- `has_many :leaderboard_entries`
- `has_many :users, through: :leaderboard_entries`

### Notes

- Supports both global and server-specific leaderboards.

---

## LeaderboardEntry Model

**Table Name:** `leaderboard_entries`

### Schema

| Column          | Type       | Constraints                        |
|-----------------|------------|------------------------------------|
| `id`            | `integer`  | Primary key                        |
| `leaderboard_id`| `integer`  | `null: false`, `foreign_key: true` |
| `user_id`       | `integer`  | `null: false`, `foreign_key: true` |
| `points`        | `integer`  | `null: false`                      |
| `rank`          | `integer`  | `null: false`                      |
| `created_at`    | `datetime` |                                    |
| `updated_at`    | `datetime` |                                    |

### Associations

- `belongs_to :leaderboard`
- `belongs_to :user`

---

## Associations Summary

### User

- **Associations:**
  - `has_one :wallet`
  - `has_many :server_users`
  - `has_many :servers, through: :server_users`
  - `has_many :transactions`
  - `has_many :inventories`
  - `has_many :items, through: :inventories`
  - `has_many :scores`
  - `has_many :treasure_finds`
  - `has_many :leaderboard_entries`
  - `has_many :leaderboards, through: :leaderboard_entries`

### Wallet

- `belongs_to :user`

### Transaction

- `belongs_to :user`
- `belongs_to :item, optional: true`

### Item

- `has_many :inventories`
- `has_many :users, through: :inventories`
- `has_many :transactions`
- `has_many :treasures`
- `has_many :item_effects`

### Inventory

- `belongs_to :user`
- `belongs_to :item`

### Server

- `belongs_to :creator, class_name: 'User', foreign_key: 'created_by'`
- `has_many :server_users`
- `has_many :users, through: :server_users`
- `has_many :grid_cells`
- `has_many :scores`

### ServerUser

- `belongs_to :user`
- `belongs_to :server`
- `has_one :score`

### GridCell

- `belongs_to :server`
- `belongs_to :content, optional: true`
- `belongs_to :treasure, optional: true`

### Content

- `has_many :grid_cells`

### Treasure

- `has_many :grid_cells`
- `belongs_to :item, optional: true`
- `has_many :treasure_finds`

### TreasureFind

- `belongs_to :user`
- `belongs_to :treasure`
- `belongs_to :server`

### Score

- `belongs_to :user`
- `belongs_to :server`

### Leaderboard

- `has_many :leaderboard_entries`
- `has_many :users, through: :leaderboard_entries`

### LeaderboardEntry

- `belongs_to :leaderboard`
- `belongs_to :user`

---

## Notes and Next Steps

- **Treasures and Grid Cells:**
  - Treasures can be hidden on grid cells and unlocked based on criteria.
  - Upon discovery, a `TreasureFind` is recorded, and rewards are given.

- **Player Scores and Leaderboards:**
  - Scores are tracked per server in the `scores` table.
  - Leaderboards aggregate scores for competition.

- **Transactions and Purchases:**
  - All transactions are logged with detailed information.
  - Supports mock payments and currency conversion.

- **Item Effects and Categories:**
  - Items are organized by category.
  - Level requirements control item accessibility.

- **Security and Authentication:**
  - User authentication is handled by Devise or OmniAuth.
  - The schema is designed for compatibility with these gems.

