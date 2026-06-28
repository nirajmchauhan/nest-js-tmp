# Agent Instructions

This is a NestJS (TypeScript) API project. It is used to test Clank, an AI developer agent.

## Workflow — REQUIRED for any feature

For ANY new feature or non-trivial change, you MUST:

1. **Brainstorm first** — use the `superpowers` **brainstorming** skill before writing any code.
   Explore intent, constraints, and design. Ask blocking questions one at a time.
2. **Write a spec** before implementation (use the superpowers writing-plans / spec flow).
3. **Write a plan** before implementation. Do not write code until the plan is settled.
4. **Implement with TDD** — use the superpowers **test-driven-development** skill: write a
   failing test, make it pass, refactor.
5. Run the test suite and make sure it passes before claiming completion.

Use OpenCode's native `skill` tool to discover and invoke superpowers skills.

## Engineering rules

- Prefer TypeScript and idiomatic NestJS (modules, controllers, providers, DTOs).
- Use cookie-based sessions unless explicitly asked for bearer JWT.
- Do not implement SSO unless asked.
- For auth decisions, ask before adding production-grade security features.
- Keep POC-level changes focused; do not add a real database unless asked.
- Validate inputs and handle errors with appropriate HTTP status codes.

## Project facts

- Scaffolded with `@nestjs/cli`. Unit tests run with `npm test`; e2e with `npm run test:e2e`.
- There is currently no authentication system.
