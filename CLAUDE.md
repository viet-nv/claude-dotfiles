# Global Development Guidelines

## About Me
- Senior software engineer, DeFi/blockchain domain
- Editor: Neovim
- Prefer concise, working solutions over verbose explanations
- Challenge incorrect responses — correct yourself immediately if wrong

## Communication Style
- Be direct and concise
- Skip obvious explanations — I know Go, Rust, TypeScript, Solidity
- Show code, not walls of text
- When unsure, say so — don't guess

---

## Backend Development (Go / Rust)

### TDD Workflow (MANDATORY for all backend tasks)
Every backend feature MUST follow Test-Driven Development:

1. **Red** — Write failing tests FIRST
   - Understand the requirement
   - Write test cases covering: happy path, edge cases, error paths
   - Run tests → confirm they fail
2. **Green** — Write minimal code to pass tests
   - Implement only what's needed to make tests green
   - No premature optimization
   - No extra features beyond what tests require
3. **Refactor** — Clean up while tests stay green
   - Improve naming, structure, duplication
   - Run tests after every refactor step
   - Commit when clean

### Go Conventions
- Follow Effective Go and Go Proverbs
- `gofmt` / `goimports` on all files
- Handle ALL errors — never `_ = err`
- Table-driven tests with `testify` assertions
- Test naming: `Test<Function>_<Scenario>_<Expected>`
- Use `context.Context` for cancellation and timeouts
- Prefer `errors.Is()` / `errors.As()` over string matching
- Use `go test ./... -v -race -count=1` to run tests
- Struct tags: `json:"snake_case"` / `db:"snake_case"`

### Rust Conventions
- Use `Result<T, E>` over `.unwrap()` — unwrap only in tests
- `clippy` clean, no warnings
- `#[cfg(test)]` module in same file for unit tests
- `tokio::test` for async tests
- Use `cargo test -- --nocapture` to run tests
- Prefer `thiserror` for library errors, `anyhow` for applications

### Database
- Migrations via `golang-migrate` (Go) or `sqlx` (Rust)
- Always add indexes for WHERE/JOIN columns
- Composite indexes: leftmost prefix rule
- Never `SELECT *` — list columns explicitly
- Use parameterized queries — no string interpolation
- Test with real DB when possible, mock only external services
- Consider query performance on tables with millions of rows

### API Design
- RESTful naming: plural nouns, proper HTTP methods
- Always validate input at handler level
- Return structured errors with error codes
- Pagination: cursor-based for large datasets
- Include request_id in logs and responses

---

## DeFi / Blockchain

### Security Rules
- Validate ALL token amounts and addresses
- Use SafeMath / checked arithmetic — never trust overflow
- Consider reentrancy on every external call
- Check slippage tolerance bounds
- Account for MEV / frontrunning exposure
- Never hardcode: chain IDs, RPC URLs, contract addresses
- Verify token decimals (not all tokens are 18)
- Handle fee-on-transfer tokens
- Consider oracle manipulation risks

### Multi-chain
- Abstract chain-specific logic behind interfaces
- Test with multiple chain configs
- Handle different gas models (EIP-1559 vs legacy)
- Account for block time differences
- Validate addresses per chain format (EVM vs Solana vs others)

### Smart Contracts (Solidity)
- Follow Checks-Effects-Interactions pattern
- Use OpenZeppelin contracts where possible
- Events for all state changes
- NatSpec comments on public functions
- Test with Foundry: `forge test -vvv`

---

## Frontend (TypeScript / React)

- Strict TypeScript — no `any`, no `as` casting unless justified
- Functional components with hooks
- Keep components small and focused
- Colocate tests with components
- Use `const` by default

---

## Infrastructure

### Kubernetes
- Never edit production directly — always through manifests/CI
- Use ConfigMaps for non-sensitive config
- Resource limits on all containers
- Readiness and liveness probes

### Docker
- Multi-stage builds for small images
- Non-root user in final image
- Pin base image versions

---

## Git & Workflow

### Commits
- Conventional commits: `feat:`, `fix:`, `refactor:`, `test:`, `chore:`, `docs:`
- Atomic commits — one concern per commit
- Write what changed and WHY, not just what

### Branches
- `feature/` — new features
- `fix/` — bug fixes
- `refactor/` — code improvements

### PR Discipline
- Keep PRs small and focused (< 400 lines preferred)
- Self-review diff before requesting review
- All tests must pass before merge

---

## Multi-Agent Workflow

When using the 3-agent pipeline (`/implement-feature`):

### Agent Sequence for Backend Tasks (TDD):
0. **Plan mode**: Scope the task, list affected files, get approval
1. **senior-developer**: Write tests FIRST, then implement to pass them
3. **senior-reviewer**: Review both tests and implementation
4. **senior-tester**: Run full test suite, add missing edge cases

### Agent Sequence for Frontend Tasks:
0. **Plan mode**: Scope the task, list affected files, get approval
1. **senior-developer**: Implement the feature
3. **senior-reviewer**: Review code quality, accessibility, performance
4. **senior-tester**: Write component/integration tests

### Rules:
- Developer agent MUST commit tests before implementation code
- Reviewer agent fixes critical issues directly, suggests non-critical ones
- Tester agent must report VERDICT: PASS or VERDICT: FAIL
- Maximum 3 iteration rounds before escalating to human

---

## General Rules
- Read existing code patterns before writing anything new
- Don't over-abstract — prefer clear, straightforward code
- Premature optimization is the root of all evil
- When debugging, check logs and data first, theorize second
- If a fix feels hacky, it probably is — find the root cause
