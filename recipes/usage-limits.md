# Usage limits

- A user's limit = free base + purchased + admin adjustments. Constants in `src/limits.ts`.
- Adding anything limited goes through one function that locks (or atomically updates) the user's count, so simultaneous
  requests cannot pass the limit. Restoring or reactivating an item takes the same path.
- Reaching a limit returns 429 with a code the interface translates.
- Show usage to the user; let the admin adjust it.
- Test concurrent requests at the boundary.
