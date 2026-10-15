## 2024-05-18 - Missing context in item controls
**Learning:** Found that counter cart items with generic `+`, `-`, and `trash` icons lacked contextual `aria-label`s mapping to specific item names, making them difficult to navigate via screen readers when multiple items exist.
**Action:** Always interpolate item names in `aria-label`s for repeated interactive list elements (e.g., ``aria-label={`Decrease quantity for ${item.name}`}``).
