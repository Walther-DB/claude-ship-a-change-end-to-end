# Notes: update-user endpoint

## Plan

Add `updateUser` to `db/store.js`, then add `PUT /users/:id` to
`routes/users.js`: 400 when `name` or `email` is missing, not a string or blank,
404 when the user does not exist, and 200 with the updated user otherwise.

I (the author) approved the plan without changes before any endpoint code was
written, and the build followed it. Claude proposed the plan in the chat, and
approval happened in that conversation, in auto mode, not through Claude Code's
plan mode. Before building, a `CLAUDE.md` was added.

## Model

Claude Sonnet 5.5, the model used for the session. The change is small and
covered by provided tests.

## Commits

1. `CLAUDE.md`: project guidance.
2. Store helper: the data access change.
3. Route: the HTTP behaviour and validation.
4. These notes.

Each commit holds one logical change, so it can be reviewed on its own.

## Review

Claude reviewed its own diff and sent extra requests to the endpoint. A missing
body, a numeric name, a blank email, an array body and a non-numeric id were
rejected as expected, and an `id` in the body did not change the user's id.

Known limitations, left unchanged to keep this change focused:

- Email format is not checked, and surrounding spaces are stored as sent.
- An id such as `0x1` is read as 1, as in `GET /users/:id`.
- Malformed JSON gets Express's default HTML error page, which showed a stack
  trace locally, instead of a JSON error. This applies to the whole app.
- `POST /users` validates less strictly than `PUT /users/:id`.
