# UI Copy

UI copy helps users act. It should be specific, brief, recoverable, and consistent with the product's terminology.

Use this reference for button labels, forms, errors, empty states, onboarding, confirmation dialogs, and marketing copy cleanup.

## Button and action labels

Use outcome-specific labels:

- Bad: `OK`, `Submit`, `Yes`, `Click here`, `Continue` when the destination is unclear.
- Good: `Save changes`, `Create project`, `Delete 5 files`, `Send invite`, `View billing`.

For destructive actions, name the destructive outcome. If the action affects multiple items, include the count.

## Error messages

Good errors answer:

1. What happened?
2. Why, if known?
3. How to recover?

Patterns:

- Format: `[Field] needs [format]. Example: [example].`
- Required: `Enter [field] to continue.`
- Permission: `You do not have access to [thing]. Ask an admin for access.`
- Network: `We could not reach [service]. Check your connection and try again.`
- Server: `Something went wrong on our end. Try again, or contact support if it keeps happening.`

Do not blame the user. Do not make jokes in high-friction or high-stakes errors.

## Empty states

Useful empty states:

- Acknowledge what is missing.
- Explain what will appear here or why it matters.
- Offer the next action when one exists.

Bad: `No data`.
Good: `No invoices yet. Paid invoices will appear here after your first billing cycle.`

## Confirmation dialogs

Avoid confirmation dialogs for low-risk actions. Prefer undo when practical.

When confirmation is required:

- Title names the action.
- Body states consequence.
- Buttons are specific: `Delete workspace` and `Keep workspace`, not `Yes` and `No`.

## Terminology

Pick one term and use it everywhere. Do not vary words for style.

Examples:

- `Sign in` vs `Log in`.
- `Delete` vs `Remove` vs `Trash`.
- `Settings` vs `Preferences`.
- `Create` vs `Add` vs `New`.

If project vocabulary exists, follow it even if a generic UX rule would choose a different word.

## Translation-friendly copy

- Keep full sentences together as one string.
- Do not concatenate fragments around variables.
- Use pluralization/localization utilities when available.
- Avoid narrow fixed-width controls for labels.
- Avoid idioms, puns, and culture-specific jokes in core flows.

## Prose

For AI writing tells in any copy, use the `unslop` skill.

## Copy review checklist

- Does every button say what happens?
- Does every error give a recovery path?
- Does every empty state help the user move?
- Is terminology consistent with the app?
- Can the sentence belong only to this product, or could any competitor say it?
