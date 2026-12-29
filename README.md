# ClearPaper

ClearPaper helps teachers compose worksheets with questions and geometry diagrams, lay them out on paper and share resources with other teachers.

The Vue editor keeps track of worksheet drafts and figures. The paper layout code calculates page dimensions and breaks for printing. The Spring Boot API handles teacher accounts, the resource library, sharing and backups.

## Run locally

Use Java 17, Maven and Node.js 24.11.1, the version pinned in `Frontend/.nvmrc`. The current backend configuration uses PostgreSQL, Flyway and Supabase authentication.

1. In `Backend`, copy `.env.example` to `.env`. Supply the database connection and Supabase URL for a development project. Use a disposable database where Flyway can create the `clearpaper` schema.
2. In `Frontend`, copy `.env.example` to `.env`. Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` for the same project. Keep database credentials and privileged keys out of the frontend.
3. From `Backend`, run `mvn spring-boot:run`.
4. In another terminal, run `npm ci` and `npm run dev` from `Frontend`. Open the URL printed by Vite. Its default API proxy points to `http://127.0.0.1:8080`.

Sign in with a teacher account to work with the library. Start with a short worksheet and inspect the page breaks before printing.

## Checks

From `Frontend`, run `npm run check` for formatting checks, unit tests and the production build. From `Backend`, run `mvn test` for the backend tests. On Windows, `scripts/build.ps1` runs the frontend checks followed by Maven verification with the frontend profile.

## From a diagram to a printed worksheet

1. Open the teacher studio at `/teacher/studio` to work on a geometry figure. The geometry module lives in `Frontend/src/features/diagrams/`.
2. Open `/teacher/worksheets` to compose questions. The worksheet module attaches a figure to a question and normalizes the draft before validation.
3. Choose the paper size and orientation. The layout code uses question heights, available page space and explicit breaks to divide the worksheet into pages. Check that the diagram and its question stay together in the print preview.
4. Use the teacher library at `/teacher/library` to organize saved resources. Save before closing the editor. Its in-memory draft map is separate from the server library.

## Resource lifecycle

| Operation | API | What to check |
| --- | --- | --- |
| Browse or create | `GET` or `POST /api/library/resources` | A saved item appears in the authenticated teacher’s library. |
| Open or update | `GET` or `PUT /api/library/resources/{id}` | Reopen the item to confirm the saved content. |
| Share | `POST /api/library/resources/{id}/shares` | Choose `VIEW` for reading or `COPY` when the recipient should be able to make a copy. |
| Export | `GET /api/library/resources/{id}/export` | The backup includes a format identifier, version and resource content. |
| Import | `POST /api/library/import` | Check the restored name, type and diagram before editing it. |

An export covers one resource. Keep a separate database backup if you need to recover accounts, collections and sharing records.

## Where to make changes

- **Editor** — `Frontend/src/features/worksheets/worksheets.js` manages questions, draft selection and figure updates. `paper.js` handles dimensions, pagination and the print frame.
- **Navigation** — `Frontend/src/app/routes.js` defines teacher and student destinations. A route entry alone does not establish a complete assignment workflow.
- **API** — `LibraryController` receives resource and collection requests. `LibraryService` handles library operations, and `ResourceValidator` checks resource data. Sharing and backup have separate controllers.
- **Database** — Flyway reads `Backend/src/main/resources/db/postgresql/`. Review these migrations when changing users, the library or resource shares.

## Diagnosing a local run

If the editor reports missing authentication settings, restart Vite after changing the frontend environment file. If login works but library requests fail, check the API process and `VITE_API_PROXY_TARGET` before changing the database. For migration failures, check the PostgreSQL connection and permission to create or use the application schema.

The frontend unit tests cover geometry edits, paper layout and worksheet models. Backend tests cover authentication and library requests. The separate `postgres-it` Maven profile targets database migration checks. Passing the frontend suite alone does not verify a database upgrade.
