# Backend

The backend is added in the second semester. Until then this folder only contains this file.

## Adding a backend

1. Use a backend template, e.g. [Template_Node_Express](https://github.com/DHBW-KA-Webengineering/Template_Node_Express).
2. Copy its content (`src`, `tests`, `package.json`, `tsconfig.json`, `eslint.config.mjs`, lock file, ...) into this folder.
3. Copy its workflow to `.github/workflows/build-backend.yml` in this repository and adapt it so that it only runs for the backend:
   - add `paths: "Backend/**"` to the `push` and `pull_request` triggers
   - add `defaults.run.working-directory: Backend` to the job
   - prefix file paths used by actions with `Backend/` (e.g. cache keys and the uploaded `dist` folder)

## Connecting frontend and backend

During development the frontend forwards every request starting with `/api` to `http://localhost:80`, the port used by Template_Node_Express (see `server.proxy` in [`../Frontend/vite.config.ts`](../Frontend/vite.config.ts)). A request to `/api/todos` in the frontend therefore reaches `/todos` in the backend. Adjust the port there if your backend listens on a different one.
