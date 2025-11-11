There are some entries that needed specific handling in order to make it work with Optolith. This document shall provide an overview about these cases and decisions.

- **Language Specializations:** The optional rule is implemented with a separate general special ability that hosts the actual rules text, which is why the optional rule instance itself only contains.
- **Derived Instances:** Some instances will be derived based on values provided in other instances. This is especially important for derived select options for activatable entries (advantages, disadvantages, special abilities).
  - Trade Secret instances for crafting items are being generated automatically based on the *complexity* value of items.
  - Trade Secret instances for elixirs are being generated automatically based on the trade secret value of elixirs.

This list may be incomplete and will be added to whenever more of the old undocumented decisions are “stumbled over”.
