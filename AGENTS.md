# SynergyAi

AI web design and general prompt tooling (see `README.md`). This repository is currently a placeholder: there is no application source, dependency manifest, or service definitions yet.

## Cursor Cloud specific instructions

### Repository state

- **Tracked content:** `README.md` only (no `package.json`, `pyproject.toml`, Docker Compose, or CI config).
- **No services to start** until application code and run scripts are added.
- **No lint or test commands** are defined in-repo yet.

### VM baseline (available when you add code)

The Cloud Agent VM includes common tooling without extra setup:

| Tool | Notes |
|------|--------|
| Node.js | v22 via nvm (`node`, `npm`, `pnpm`, `yarn`) |
| Python | 3.12 (`python3`, `pip`) |
| Git | Standard clone/commit workflow from `/workspace` |

### When application code lands

After the first dependency manifest appears, update the VM **update script** (via `SetupVmEnvironment`) to match that stack—for example `npm install`, `pnpm install`, or `pip install -r requirements.txt`. Document non-obvious startup steps here (ports, env files, local databases), but keep the automatic update script limited to dependency refresh only.

### Running / testing (future)

Once scripts exist in the repo, prefer whatever the root `README` or package manifest documents (e.g. `npm run dev`, `pnpm test`, `make lint`). Until then, there is nothing to build, lint, or run beyond verifying the repo checkout.
