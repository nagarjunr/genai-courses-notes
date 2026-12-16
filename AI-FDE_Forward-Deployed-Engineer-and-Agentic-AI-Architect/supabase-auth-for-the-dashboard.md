# Supabase Auth for the Dashboard

Day 5 adds sign-in to the claims dashboard. It has nothing to do with AI, but it is plumbing the product needs before it goes on the internet in week 3. Supabase already gives the product its Postgres database (see [Supabase for agent state](supabase-for-agent-state.md)), and it also offers authentication, so the course uses it for sign-in too. This note covers the design and the setup choices.

## What changes

Handlers must sign in before they sign off a claim or start a dispatch.

```mermaid
flowchart LR
    H["Handler"] -->|"email + password"| SB["Supabase Auth"]
    SB -->|"signed-in session"| D["Dashboard in the browser"]
    D -->|"sign off, start dispatch"| B["Backend"]
    B -->|"checks the sign-in with<br/>Supabase's public key"| SB
```

## Setup choices

| Where | Setting | Why |
| --- | --- | --- |
| In Supabase | **Handlers** are added by hand, with one shared password (or different ones if you like). | A fixed set of users is enough for the product. |
| In Supabase | **Email auto-confirmed**, so nothing is sent. | The addresses are fake. No one has to open an email to confirm. |
| In Supabase | **Sign-ups turned off.** | Only the fixed handlers can sign in. |
| In `.env` | **Supabase URL and publishable key.** | Public, and sent to the browser. They only tell the frontend which system to sign in to. |
| In `.env` | **Handler password.** | So Claude Code can test the sign-in with browser checks. |
| In `.env` | **No Supabase secret.** | The backend verifies sign-ins using Supabase's public key. The database connection details are already in `.env`. |

The publishable key is safe to expose. A secret key is not. Needing no secret here is a nice property of the design.

## Setup outline (what, not every click)

- The course's three handlers (**Dana, Marcus and Priya**) become three Supabase users, each with an email, the same strong password and "auto-confirm user" ticked (no confirmation email is sent).
- The `.env` file gets `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` (both from the project's Connect button under Framework) and `HANDLER_PASSWORD`. Save the file.
- In Authentication, Sign In / Providers, turn off **Allow new users to sign up** and save.
- A check cell confirms the settings are found, sign-ups are off and all three handlers can sign in. If it fails, recheck the passwords and that `.env` was saved.

## More options

Supabase auth is feature-rich. Email and password is just the simplest. You can use social sign-on such as Google, or go passwordless with passkeys. Google sign-on needs setting up inside Google, which is tedious, so the course skips it, but it is fully supported.

If you took the lecturer's production-track course you used Clerk for this. It is the same kind of thing. Since the product already uses Supabase, it makes sense to use it for auth too.

## A fail-safe credit limit on the OpenRouter key

The lab also ends by checking that the OpenRouter API key has a **fixed credit limit**. In the OpenRouter dashboard, API Keys, edit the key and set a credit limit. The lecturer suggests **$1 a day**: a final hard stop even if the code's budget control fails. If you create a new key, overwrite `OPENROUTER_API_KEY` in `.env` and save. The improver is told to stay within a budget, but it is autonomous and could change how it improves. So you want an absolute limit set outside the agent, at the key itself. (see [Self-improving agents](self-improving-agents.md))

## Common pitfalls

- **Leaving sign-ups on.** Anyone could create an account.
- **Putting a secret in the frontend.** Only the URL and publishable key go to the browser.
- **Trusting only the budget in the prompt.** An agent can ignore or rewrite its own instructions. Use a limit on the key.
- **Real passwords in notes or the repo.** Keep the handler password in `.env`, not in code. (my addition)

## Related

- [Supabase for agent state](supabase-for-agent-state.md)
- [Making the product durable: sign-off in the dashboard](durable-approvals-in-the-product.md)
- [Self-improving agents](self-improving-agents.md)
