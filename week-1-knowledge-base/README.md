 Knowledge Base / Support Docs API: Week 1 (Schema Design & Raw SQL)

## Project Overview Task 1
This is the first layer of my capstone project, a Knowledge Base / Support Docs API.
In Week 1 I design and build the PostgreSQL database using raw SQL. In the following
weeks, the database will be connected to Django to build a REST API.

The database stores users, the documents they write, the categories the documents
belong to, and the tags used to label them.

## Project Structure
```
week-1-knowledge-base/
├── database/
│   ├── schema.sql      # creates all tables and constraints
│   ├── seed.sql        # realistic sample data
│   ├── queries.sql     # five analytical queries
│   └── indexes.sql     # index added after EXPLAIN analysis
├── scripts/
│   └── connect_db.py   # connects Python to PostgreSQL and runs queries
├── docs/
│   └── erd.png         # entity relationship diagram
├── .env.example        # template for database settings
├── .gitignore
├── requirements.txt
└── README.md
```
## ERD

![ERD diagram](docs/erd.png)
## Database Design Task 2

The database stores a knowledge base where users write documents, and each
document belongs to a category and can have several tags. It has five tables:

- **users**: the people who write documents (username, email, password hash, role).
- **categories**: the topics that group documents, such as Python or PostgreSQL.
- **documents**: the articles themselves (title, content, status, dates).
  Each document stores the `user_id` of its author and the `category_id` of its category.
- **tags**: short labels, such as "api" or "testing", that describe documents.
- **document_tags**: a link table that connects documents and tags.

### Relationships
- One user can create many documents (one-to-many).
- One category can contain many documents (one-to-many).
- One document can have many tags, and one tag can belong to many documents
  (many-to-many). The `document_tags` table handles this with two foreign keys.

### Third Normal Form (3NF)
Each fact is stored in one place only. A document stores the user's id, not the
user's name, and the category's id, not the category's name. Tags are stored once
in `tags`, not as a list inside `documents`.