# CSS for a kiosk and staff interface

Learn the cascade, inheritance, specificity, and source order so you can tell why a declaration wins. The box model accounts for content, padding, border, and margin. Learn normal flow before taking elements out of it with absolute or fixed positioning. Use browser DevTools to inspect the winning rules, computed dimensions, and layout guides. [MDN CSS layout](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout)

| Tool | Use it for |
| --- | --- |
| Flexbox | A row or column of actions that can wrap as space changes. |
| Grid | A queue and detail panel arranged across columns, collapsing to one column on a small screen. |
| Relative units and sensible widths | Text and layouts that tolerate zoom, longer translated labels, and varying device widths. |
| Design tokens through custom properties | Shared spacing and color values with a clear semantic name. |
| Focus styles and contrast | A visible location for keyboard users and reliably legible errors and statuses. |

## Exercise

Lay out a staff queue and detail panel with CSS Grid. Let form actions wrap with Flexbox. Check a narrow touchscreen viewport, a wide monitor, 200% text zoom, and a longer translation. Verify that critical controls remain reachable, focus is visible, and status never depends on color alone. Test the visitor flow by keyboard and the kiosk flow by touch. [W3C accessibility quick reference](https://www.w3.org/WAI/WCAG22/quickref/) · [Playwright](../playwright/README.md)
