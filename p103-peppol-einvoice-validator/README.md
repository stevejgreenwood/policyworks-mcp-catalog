# PolicyWorks Peppol E-Invoice Validator (P103)

Validates Peppol invoices against EN 16931 and supported regional e-invoice profiles, including UBL 2.1, CII and A-NZ Peppol. It also extracts invoice summaries and generates UBL XML. The checks are informational and do not certify conformance or provide tax or legal advice.

- Remote MCP URL: https://peppol.policyworks.com.au/mcp
- Transport: Streamable HTTP
- Website: https://peppol.policyworks.com.au/
- MCP server name: PolicyWorks Peppol E-Invoice Validator

## Authentication

Connecting and listing tools needs no sign-in. The free allowance for anonymous calls is 5 per hashed IP per UTC day. For more, use OAuth 2.1 (authorisation code with PKCE S256 and dynamic client registration) or send a prepaid API key as `X-API-Key` or `Authorization: Bearer`.

## Tools

| Tool | Description |
| --- | --- |
| validate_ubl_einvoice | Check supported invoice fields and totals. Uses one credit. |
| extract_einvoice_summary | Extract normalised invoice fields and exact decimal strings. Uses one credit. |
| generate_ubl_einvoice | Generate UBL XML and run local quality checks. Uses one credit. |
| list_einvoice_profiles | List supported profiles. Free. |

## Pricing (USD)

Prices are in US dollars with no tax added.

| Pack | Price | Credits |
| --- | --- | --- |
| Free | US$0 | 5 calls per IP per day |
| Starter | US$19 | 2,500 credits |
| Pro | US$49 | 15,000 credits |
| Team | US$149 | 75,000 credits |

## Privacy and support

- Privacy: https://policyworks.com.au/privacy
- Support: support@policyworks.com.au
- Publisher: PolicyWorks Pty Ltd (ABN 62 634 377 987)

## Licence

MIT. See [LICENSE](LICENSE).
