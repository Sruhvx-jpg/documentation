# Profile: API & Protocol Docs

Domain: HTTP/RPC API reference docs, wire protocol specifications, RFC compliance sections, and error tables.

## Index

| ID | Rule | Focus |
| --- | --- | --- |
| `PROF-API` | [API & Protocol Docs](#prof-api-api--protocol-docs) | Exact schemas, unambiguous normative rules, vertical error lists, wire traces |

---

## `PROF-API`: API & Protocol Docs

* **Order**: Endpoint / frame overview -> Auth & headers -> Request/wire schema -> Response & error states.
* **Rules**:
  - Exact field types and normative requirements.
  - Avoid ambiguous modals (*may*/*might* when behavior is mandatory).
  - List error codes vertically.
  - Add a wire-level byte or frame trace for edge cases.

### Before (Ambiguous Modals, Inline Errors, Unverified Spec Reference)
> `POST /v1/objects` may accept a `Content-Length` or chunked body. If you send both, the server might reject it or ignore `Content-Length` per HTTP specs. Errors include 400 for bad headers, 413 if it is too large, and 500 for internal issues.

### After (Exact Headers, Verified RFC 9112 §6.3 Rule, Vertical Errors & Wire Trace)
> #### `POST /v1/objects` — Upload Object
> This endpoint stores one binary object in the active bucket.
>
> ##### Required Headers
> * `Host`: Target authority (mandatory under RFC 9112 §3.2).
> * `Content-Length`: Exact body size in bytes (`0` to `104857600`, 100 MiB max).
>
> ##### Framing Rule (RFC 9112 §6.3)
> This server rejects any request that carries both `Transfer-Encoding` and `Content-Length`. This check blocks HTTP request smuggling (a framing mismatch attack between proxies and origin servers).
>
> > "If a message is received with both a Transfer-Encoding and a Content-Length header field, the Transfer-Encoding overrides the Content-Length." — RFC 9112 §6.3
>
> ##### Error Responses
> * `400 Bad Request`: The request omits `Host`, sends an invalid `Content-Length`, or sends both `Transfer-Encoding` and `Content-Length`.
> * `413 Content Too Large`: `Content-Length` is more than `104857600` bytes.
> * `500 Internal Server Error`: The storage node failed to write the object or compute its checksum.
>
> ##### Wire Trace (Rejected Dual-Framing Request)
> ```text
> Client -> Server:
>   POST /v1/objects HTTP/1.1\r\n
>   Host: storage.internal\r\n
>   Content-Length: 12\r\n
>   Transfer-Encoding: chunked\r\n\r\n
> Parser check: both Content-Length and Transfer-Encoding exist -> reject before body read
> Server -> Client:
>   HTTP/1.1 400 Bad Request\r\n
>   Connection: close\r\n\r\n
> ```
