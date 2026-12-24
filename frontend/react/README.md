# React for an approval interface

Build a screen where staff can review a visit and visibly confirm the result. Render from props and state. Props convey a parent's inputs, and state represents information the component or a shared owner remembers. Keep the persisted visit state distinct from the current form draft.

## Concepts to practice

- **Components and identity.** Split a queue into a list, visit summary, and review panel. Use stable visit IDs as keys so a list reorder keeps rows associated with the correct visits.
- **Controlled inputs.** Store the current questionnaire or review answer in state and update it through events. Compute derived values, such as whether the form is valid, from the existing state during render.
- **Effects.** Use an effect for external synchronization, such as subscribing to a socket. Unsubscribe in its cleanup. Submit a decision from the event handler for an explicit click or form submit. [Synchronizing with effects](https://react.dev/learn/synchronizing-with-effects)
- **Async UI.** Model loading, empty, submitting, succeeded, and failed states. On a conflict, reload the authoritative visit and let staff reconcile their form. Make a socket update visible without overwriting an unsaved edit.
- **Accessibility.** Use native buttons and form labels, visible keyboard focus, and meaningful loading or error feedback. When moving to a new step, keep focus predictable. [React quick start](https://react.dev/learn) · [WAI forms tutorial](https://www.w3.org/WAI/tutorials/forms/)

## Exercise

Build a staff review page backed by a small fixture. Select a visit, approve it once, and show the returned state. Simulate a stale version and give the reviewer a clear refresh action. Add a chat-triggered draft preview as a later step, then verify a user can edit the same configuration from the form. [TypeScript](../typescript/README.md) · [Playwright](../playwright/README.md) · [Gemini](../../workplace/gemini/README.md)
