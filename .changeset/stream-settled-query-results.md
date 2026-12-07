---
"@apollo/client-react-streaming": patch
---

Transport the result of a query that settled before rendering started, e.g. one awaited in a router loader, right after the event that starts the query. It used to arrive after the values of the hooks that rendered it, so the browser showed the query as loading for a moment after hydration.
