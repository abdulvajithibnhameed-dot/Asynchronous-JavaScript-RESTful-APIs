# Asynchronous JavaScript & RESTful APIs

A minimal example showing how to use `async/await` with the Fetch API to consume a RESTful API.

## Files

- `api-example.js` — GET and POST request functions using async/await

## Requirements

- A modern browser, or Node.js 18+ (native `fetch` support)
- No external dependencies

## Usage

```bash
node api-example.js
```

Or include it in an HTML file via a `<script type="module">` tag and call the functions from the browser console.

## What's Inside

### `getUsers()`
Sends a `GET` request to fetch a list of users and logs the result.

### `createUser(user)`
Sends a `POST` request with a JSON body to create a new user.

## Key Concepts

| Concept | Purpose |
|---|---|
| `async/await` | Writes asynchronous code in a synchronous, readable style |
| `try/catch` | Catches network failures and rejected promises |
| `response.ok` | Verifies the HTTP status before parsing the response body |
| `fetch()` | Native browser/Node API for making HTTP requests |

## Extending This

- Add `PUT` and `DELETE` functions following the same pattern (change `method` and, for `PUT`, include a `body`)
- Add request timeouts using `AbortController`
- Add retry logic for failed requests
- Swap `jsonplaceholder.typicode.com` for your own API base URL

## License

Free to use and modify.
