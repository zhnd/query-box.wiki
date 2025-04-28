This guide will help you set up and run QueryBox locally. Follow the steps below to install prerequisites, configure the environment, run database migrations, and start the app.

> This is the macOS version. For other operating systems, please refer to the installation content and handle the environment dependencies accordingly.

## Prerequisites
- Rust

Install via [rustup](https://github.com/rust-lang/rustup) using the following command:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

- Node.js

Download and install from [https://nodejs.org](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)

For specific version information, please check the [.nvmrc](https://github.com/zhnd/query-box/blob/main/.nvmrc) file. It is recommended to use [nvm](https://github.com/nvm-sh/nvm) for Node.js version management.

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

more info of install nvm: [Installing and Updating](https://github.com/nvm-sh/nvm?tab=readme-ov-file#installing-and-updating)

pnpm

Using [pnpm](https://pnpm.io) as package manager, specific version information: [package.json](https://github.com/zhnd/query-box/blob/85eca44279200b41523198e973c696bd270b8f92/package.json#L16)

```bash
npm install -g pnpm
```

- sqlx-cli

Related usage documentation：https://github.com/launchbadge/sqlx/blob/main/sqlx-cli/README.md

```bash
cargo install sqlx-cli
```

- typeshare-cli

Generate TypeScript type file, Related usage documentation：https://github.com/1Password/typeshare

```bash
cargo install typeshare-cli
```

## Setup
1. Clone the repo and cd into it:

```bash
git clone https://github.com/your-org/query-box.git
cd query-box
```

2. Create the SQLite database file:

```bash
touch app.sqlite
```

3. Create environment variables:
Copy the template and set DATABASE_URL to point at your local database.

```bash
touch src-tauri/.env

# edit .env directly to:
# DATABASE_URL=sqlite:/absolute/path/to/query-box/app.sqlite
```

4. Run database migrations:

```bash
cd src-tauri
sqlx migrate run
```

5. Prepare SQLx for compile‑time checking:

```bash
# src-tauri
cargo sqlx prepare
```

6. Go back to the repo root and install dependencies:

```bash
cd ..
pnpm install
```

7. Start the app in development mode:

```bash
pnpm tauri dev
```

This will launch the Tauri backend and the React frontend.

You’re all set! 🎉
Feel free to open issues or submit pull requests.
