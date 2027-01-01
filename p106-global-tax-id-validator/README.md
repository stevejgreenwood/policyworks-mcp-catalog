# PolicyWorks Global Tax ID Validator (P106)

Checks business tax ID and company registration number formats and checksums for supported countries, and reports which rule failed. A format and checksum pass does not confirm that an identifier is registered with the issuing authority.

- Remote MCP URL: https://tax-id-api.steve-cc1.workers.dev/mcp
- Transport: Streamable HTTP
- Website: https://tax-id-api.steve-cc1.workers.dev/
- MCP server name: PolicyWorks Global Business Tax ID and Company Registration Validator

## Authentication

No authentication. Connecting and listing tools needs no sign-in. The free tier allows 10 validations per hashed IP per UTC day. Paid use sends a prepaid API key as `X-API-Key` or `Authorization: Bearer`.

## Tools

| Tool | Description |
| --- | --- |
| validate_tax_id | Check and normalise one identifier. Uses one credit. |
| validate_tax_ids_batch | Check 1 to 100 identifiers. Uses one credit per item. |
| list_supported_tax_ids | List the identifier types, formats and algorithms. |

## Pricing (USD)

Prices are in US dollars with no tax added.

| Pack | Price | Credits |
| --- | --- | --- |
| Free | US$0 | 10 validations per IP per day |
| Starter | US$19 | 2,500 credits |
| Pro | US$49 | 15,000 credits |
| Team | US$149 | 75,000 credits |

## Privacy and support

- Privacy: https://policyworks.com.au/privacy
- Support: support@policyworks.com.au
- Publisher: PolicyWorks Pty Ltd (ABN 62 634 377 987)

## Licence

MIT. See [LICENSE](LICENSE).
