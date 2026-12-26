# Lab Index

Source: user-supplied `portswiggerlabs(1).pdf` (15 pages). Statuses reflect supplied notes only; none are independently verified by this repository update.

| # | Category | Lab | PDF page | Current status |
|---:|---|---|---:|---|
| 1 | Authentication | Brute-forcing a stay-logged-in cookie | 1 | Documented from supplied PDF; independently unverified |
| 2 | Prototype Pollution | DOM XSS via an alternative prototype pollution vector | 2 | Documented from supplied PDF; independently unverified |
| 3 | Prototype Pollution | Client-side prototype pollution via flawed sanitization | 2 | Planned — source contains title only |
| 4 | SQL Injection | SQL injection UNION attack, finding a column containing text | 3 | Documented from supplied PDF; independently unverified |
| 5 | SQL Injection | SQL injection UNION attack, retrieving data from other tables | 3 | Documented from supplied PDF; independently unverified |
| 6 | SQL Injection | SQL injection UNION attack, retrieving multiple values in a single column | 4 | Documented from supplied PDF; independently unverified |
| 7 | SQL Injection | SQL injection attack, querying the database type and version on Oracle | 5 | Documented from supplied PDF; independently unverified |
| 8 | SQL Injection | SQL injection attack, listing the database contents on Oracle | 5 | Documented from supplied PDF; independently unverified |
| 9 | Cross Site Scripting | Reflected XSS into HTML context with most tags and attributes blocked | 7 | Documented from supplied PDF; independently unverified |
| 10 | Cross Site Scripting | Reflected XSS with Iframe | 9 | Partial conceptual notes only |
| 11 | Cross Site Scripting | Reflected XSS into HTML context with all tags blocked except custom ones | 10 | Documented from supplied PDF; independently unverified |
| 12 | Cross Site Scripting | Reflected XSS with some SVG markup allowed | 11 | Planned — source contains title only |
| 13 | JSON Web Tokens | JWT authentication bypass via unverified signature | 11 | Documented from supplied PDF; independently unverified |
| 14 | JSON Web Tokens | JWT authentication bypass via weak signing key | 11 | Documented from supplied PDF; independently unverified |
| 15 | JSON Web Tokens | JWT authentication bypass via flawed signature verification | 12 | Documented from supplied PDF; independently unverified |
| 16 | JSON Web Tokens | JWT authentication bypass via jwk header injection | 13 | Documented from supplied PDF; independently unverified |
| 17 | Information Disclosure | Information disclosure in version control history | 15 | Documented from supplied PDF; independently unverified |

## Category totals
- Authentication: 1
- Prototype Pollution: 2
- SQL Injection: 5
- Cross-Site Scripting: 4
- JSON Web Tokens: 4
- Information Disclosure: 1

**Total: 17 labs.**

## Source limitations
- `Client-side prototype pollution via flawed sanitization`: title only in source.
- `Reflected XSS with some SVG markup allowed`: title only in source.
- `Reflected XSS with Iframe`: conceptual description only; no complete reproduction.
- The final “xml” heading on page 15 has no named lab or procedure and is not counted as a lab.
