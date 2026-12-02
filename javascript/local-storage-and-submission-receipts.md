# Local Storage and Submission Receipts in JavaScript

## Overview

A resource directory can save bookmarks locally, accept recommendations for review, or do both. These actions have different outcomes: `localStorage` persists data in the current browser, while a review queue must receive a request on a server. A message that says “submitted for review” should appear only after that server acknowledges the request.

This guide uses illustrative endpoints and mock responses; it does not assume that a particular backend exists. [Resource Planet](https://resources.packscena.com/) is an example of a catalogue with browser-local favourites: its public client script stores saved item IDs in `localStorage`. That feature does not imply that a recommendation form has submitted anything to an editor.

## Key Concepts

- **Local state:** `localStorage` is scoped to an origin and browser profile; it can be unavailable or cleared. It is useful for personal bookmarks, not for notifying a remote editor.
- **Request acknowledgement:** `fetch` resolves for HTTP errors such as 400 and 500, so check `response.ok`. A 202 response commonly means accepted for processing, not published.
- **Uncertain outcomes:** a network error can happen after the server received the request. Show an uncertain status and check the submission using a server-provided ID before retrying; never claim a definite failure solely from a timeout.
- **Idempotency:** a stable request ID helps avoid duplicates only when the server explicitly supports it and applies it atomically. A request header by itself provides no such guarantee.

## Code Example: Save a Bookmark Locally

```javascript
function toggleFavorite(itemId, storage = localStorage) {
  try {
    const parsed = JSON.parse(storage.getItem('favorites') || '[]');
    const current = Array.isArray(parsed) ? parsed.filter(x => typeof x === 'string') : [];
    const next = current.includes(itemId)
      ? current.filter(id => id !== itemId)
      : [...current, itemId];
    storage.setItem('favorites', JSON.stringify(next));
    return { saved: next.includes(itemId), persisted: true };
  } catch {
    return { saved: false, persisted: false };
  }
}
```

If `persisted` is false, let the visitor know the bookmark could not be saved. Do not label it a server submission.

## Code Example: Submit to a Real Review Endpoint

```javascript
async function submitRecommendation(payload, request = fetch) {
  let response;
  try {
    response = await request('/api/recommendations', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload)
    });
  } catch {
    return { status: 'unknown', message: 'Could not confirm receipt; check before retrying.' };
  }

  if (!response.ok) {
    return { status: 'not_confirmed', httpStatus: response.status };
  }

  return { status: 'received', httpStatus: response.status };
}
```

For a real application, first implement and document the endpoint, input validation, rate limits, and an appropriate status lookup. An HTTP success only confirms the server's response; it does not prove an editor approved the item or that a public listing exists. If a service returns a receipt ID, save and use it for subsequent read-only checks. Distinguish an HTTP error response from an unknown network result; an error response may still require a status check.

## Common Use Cases

- Saving a visitor's shortlist without creating an account.
- Showing a queued-for-review state after a server acknowledges a recommendation.
- Investigating why a static-only form displays success even though no backend received data.

## Additional Resources

- [MDN: Window.localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
- [MDN: Using the Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
- [MDN: HTTP 202 Accepted](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/202)

*Prepared by Jake Tao with AI assistance; the examples are illustrative and were checked with mocked storage and HTTP responses.*
