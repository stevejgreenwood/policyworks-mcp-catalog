# PolicyWorks ATO Tax Invoice Checker (P101)

Checks Australian tax invoices against the ATO GST tax invoice requirements, ABN format and checksum rules, and rounding checks, and returns a report with citations. The checks are informational and are not tax, accounting or legal advice.

- Remote MCP URL: https://ato-invoice.policyworks.com.au/mcp
- Transport: Streamable HTTP
- Website: https://ato-invoice.policyworks.com.au/
- MCP server name: PolicyWorks ATO Tax Invoice Checker

## Authentication

Connecting and listing tools needs no sign-in. The free tier allows 5 checks per IP per Brisbane calendar day. For more, use OAuth 2.1 (authorisation code with PKCE S256 and dynamic client registration) or send a prepaid API key as `X-API-Key: atic_...` or `Authorization: Bearer atic_...`.

## Tools

| Tool | Description |
| --- | --- |
| check_ato_tax_invoice | Check Australian tax invoice fields against ATO requirements and return a compliance report with citations. Each check uses one free check or prepaid credit. |

## Pricing (USD)

Prices are in US dollars with no tax added. Credit packs are valid for 12 months.

| Pack | Price | Checks |
| --- | --- | --- |
| Free | US$0 | 5 checks per IP per day |
| Starter | US$19 | 250 checks |
| Pro | US$49 | 1,000 checks |
| Team | US$149 | 5,000 checks |

## Privacy and support

- Privacy: https://policyworks.com.au/privacy
- Support: support@policyworks.com.au
- Publisher: PolicyWorks Pty Ltd (ABN 62 634 377 987)

## Licence

MIT. See [LICENSE](LICENSE).
