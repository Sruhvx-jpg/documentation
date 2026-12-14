# Profile: READMEs, Setup Guides & CLI Runbooks

Domain: Repository READMEs, local setup guides, operator runbooks, and destructive CLI procedures.

## Index

| ID | Rule | Focus |
| --- | --- | --- |
| `PROF-RUN` | [READMEs, Setup Guides & CLI Runbooks](#prof-run-readmes-setup-guides--cli-runbooks) | Procedural STE caps, imperative commands, `CAUTION` before destructive steps |

---

## `PROF-RUN`: READMEs, Setup Guides & CLI Runbooks

* **Order**: What it does -> Prerequisites -> Quickstart steps -> Configuration -> Troubleshooting.
* **Rules**:
  - Procedural STE caps (<= 20 words/step, imperative lead, 1 command/step).
  - State preconditions *before* the command.
  - Place `CAUTION` before destructive commands (`rm`, schema drops, force pushes).

### Before (Dense Paragraph, Multiple Commands, Buried Warning)
> To get started, you should clone the repo, configure your environment variables properly, and run the reset script to clear out old data before starting the server. Note: running `make db-reset` will wipe your local database tables.

### After (Imperative STE + `CAUTION` Before Destructive Step)
> #### Prerequisites
> * Go 1.23 or newer
> * PostgreSQL 16 on `localhost:5432`
>
> #### Local Setup
> 1. Clone the repository:
>    ```bash
>    git clone https://example.com/org/ingest-api.git
>    ```
> 2. Copy the sample environment file to `.env`:
>    ```bash
>    cp .env.example .env
>    ```
> 3. Set `DATABASE_URL` in `.env` to your local PostgreSQL address.
>
> > **CAUTION:** Do not point `DATABASE_URL` at production. `make db-reset` drops all tables and erases all stored rows permanently.
>
> 4. Reset the local schema:
>    ```bash
>    make db-reset
>    ```
> 5. Start the API server:
>    ```bash
>    go run ./cmd/server
>    ```
> 6. Check the health endpoint:
>    ```bash
>    curl -f http://localhost:8080/healthz
>    ```
