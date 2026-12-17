 Knowledge Base / Support Docs API: Week 1 (Schema Design & Raw SQL)

## Project Overview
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