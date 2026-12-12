<p><img src="docs/portfolio-banner.svg" width="100%" alt="Movie Database Project — project notes in Ethan Chang's portfolio visual style"></p>

# Movie Database
**Python · PostgreSQL · SQL · Command-line application**

A collaborative movie database project built by a team of five. The terminal interface supports accounts, movie search and ratings, watch history, personal collections, following other users, and movie recommendations.

[Application commands](movies_app.py) · [Database connection](connection.py) · [Project report source](main.tex)

## How it works

```mermaid
flowchart LR
    Terminal["Interactive terminal"] --> App["movies_app.py"]
    App --> Modules["auth / movie / user / collection"]
    Modules --> DB["PostgreSQL"]
    Tunnel["connection.py · SSH tunnel"] -. connection .-> DB
```

The application shares a PostgreSQL cursor and connection across four modules. Account passwords are hashed with bcrypt. The connection script opens an SSH tunnel to the original course database host, then starts the interactive menu.

## What you can explore

| Module | Responsibility |
| --- | --- |
| [movies/auth.py](movies/auth.py) | Account creation and login |
| [movies/movie.py](movies/movie.py) | Search, viewing history, ratings, and movie rankings |
| [movies/collection.py](movies/collection.py) | Create, rename, populate, and remove collections |
| [movies/user.py](movies/user.py) | Following, profiles, and recommendations |
| [data_manager.txt](data_manager.txt) | Historical database-management and data-generation source |
| [main.tex](main.tex) | Course report and database design documentation |

## Running the original application

**Requires authorized access to the original PostgreSQL database and its populated schema.** This repository does not include a standalone database bootstrap, Docker Compose setup, or web server.

Create a Python environment and install the libraries imported by the application:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install "psycopg[binary]" sshtunnel "paramiko<4" python-dotenv bcrypt
```

The Paramiko constraint retains compatibility with the older `sshtunnel` library. There is no committed dependency lockfile.

Create a local `.env` containing your authorized credentials:

```dotenv
RIT_USERNAME=your_username
RIT_PASSWORD=your_password
```

Review the host and database name in [connection.py](connection.py), then run:

```bash
python connection.py
```

Do not commit credentials. Without the course database, you can inspect the source and report, but the interactive app cannot complete its connection.

## Example session

After signing in, enter commands exactly as shown:

```text
help
search
watch movie
rate
create collection
add
view collections
view movie rec
logout
```

Commands prompt for their remaining inputs. Use Ctrl+C to leave the application; `logout` returns to the login menu.

## Data and reproducibility

The project report describes the original dataset and database work. Raw Kaggle CSVs and a reproducible migration/import pipeline are not packaged here. `data_manager.txt` is historical source, not an installation command; inspect it before adapting it to any database.

There is no automated test suite in this snapshot. A meaningful end-to-end check requires an authorized test database with the original schema. Future reproducibility work would include migrations, a small synthetic seed dataset, and dependency locking.
