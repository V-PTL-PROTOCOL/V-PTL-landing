# Contributing to V-PTL Landing

Thank you for your interest in contributing to the V-PTL Protocol landing page.

## How to Contribute

1. Fork the repository
2. Create a feature branch (`git checkout -b feat/amazing-feature`)
3. Commit your changes using conventional commits (`git commit -m "feat: add amazing feature"`)
4. Push to the branch (`git push origin feat/amazing-feature`)
5. Open a Pull Request

## Development Setup

```bash
pnpm install
cp .env.example .env
pnpm dev
```

Visit `http://localhost:5173` to see the site.

## Commit Conventions

We follow [Conventional Commits](https://www.conventionalcommits.org):

- `feat:` New features
- `fix:` Bug fixes
- `docs:` Documentation changes
- `chore:` Maintenance tasks
- `style:` UI/UX improvements
- `refactor:` Code restructuring

## Tech Stack

- React 19 + TypeScript
- Vite
- Tailwind CSS
- Framer Motion
- Mailchimp (email collection)
- Vercel (deployment)

## License

MIT License — see [LICENSE](LICENSE) for details.