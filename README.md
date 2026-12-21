# create-next-shadcn-kit

[![npm version](https://img.shields.io/npm/v/create-next-shadcn-kit.svg?color=cb3837&logo=npm)](https://www.npmjs.com/package/create-next-shadcn-kit)
[![npm downloads](https://img.shields.io/npm/dm/create-next-shadcn-kit.svg)](https://www.npmjs.com/package/create-next-shadcn-kit)
[![license](https://img.shields.io/npm/l/create-next-shadcn-kit.svg)](./LICENSE)

> Create a Next.js app with **shadcn/ui** pre-integrated — zero config.

One command, a fresh Next.js project, Tailwind configured, shadcn/ui initialized, and your favorite components already installed. No juggling two CLIs.

## Usage

```bash
npx create-next-shadcn-kit@latest
```

Or pass a name directly:

```bash
npx create-next-shadcn-kit my-app
```

## What it does

1. Scaffolds a fresh Next.js app via `create-next-app@latest` (App Router, Tailwind, Turbopack).
2. Runs `shadcn@latest init` inside the new project.
3. Pre-installs the shadcn components you selected.
4. Wires up state management — **Redux Toolkit** (default) or **Zustand**, with a sample store and (for Redux) a `<Providers>` wrapper already mounted in `app/layout`.
5. Installs your form stack — **React Hook Form** (default) or **Formik** — and schema validation — **Zod** (default) or **Yup**; React Hook Form also gets `@hookform/resolvers` to bridge the two.
6. (Optional) Sets up **Husky + lint-staged + Prettier** with a pre-commit hook that runs `eslint --fix` and `prettier --write` on staged files.

You skip the "install Next → read shadcn docs → run a second init → add components one by one" ritual.

## Options

| Flag                                    | Description                         |
| --------------------------------------- | ----------------------------------- |
| `-y, --yes`                             | Skip prompts, use sensible defaults |
| `--ts` / `--js`                         | TypeScript (default) or JavaScript  |
| `--npm` / `--pnpm` / `--yarn` / `--bun` | Pick your package manager           |
| `--no-husky`                            | Skip Husky + lint-staged setup      |
| `--state=<lib>`                         | `redux` (default), `zustand`, `none`|
| `--form=<lib>`                          | `react-hook-form` (default), `formik`, `none` |
| `--validation=<lib>`                    | `zod` (default), `yup`, `none`      |
| `-v, --version`                         | Print version                       |
| `-h, --help`                            | Show help                           |

## Examples

```bash
# Fully interactive
npx create-next-shadcn-kit

# Non-interactive with defaults
npx create-next-shadcn-kit my-app --yes

# Use pnpm
npx create-next-shadcn-kit my-app --pnpm
```

## Requirements

- Node.js **22+** (Next.js 16 plus the pnpm/lint-staged toolchain require it)
- Network access (to fetch `create-next-app` and `shadcn`)
- Works with **npm, pnpm, yarn, bun**. All are tested end-to-end.

## Development

```bash
git clone https://github.com/NikunjSonigara/create-next-shadcn-kit.git
cd create-next-shadcn-kit
npm install
node bin/index.js test-app --yes
```

## Contributing

Issues and PRs welcome at [github.com/NikunjSonigara/create-next-shadcn-kit](https://github.com/NikunjSonigara/create-next-shadcn-kit).

## Changelog

See [CHANGELOG.md](./CHANGELOG.md) for release history.

## License

MIT
