# Sources and scope

## Official DeepSeek services
- Main website: https://www.deepseek.com/
- Web chat: https://chat.deepseek.com/
- Developer platform: https://platform.deepseek.com/
- API documentation: https://api-docs.deepseek.com/
- API base URL documented by DeepSeek: https://api.deepseek.com

The workflow resolves A records for these hostnames:
- deepseek.com
- chat.deepseek.com
- api.deepseek.com
- platform.deepseek.com
- api-docs.deepseek.com

## IPv4
Each current DNS A-record answer is written as an individual `/32` route. DNS answers are dynamic and may vary by resolver, geography, CDN, and time. They are not a stable provider-published CIDR allocation.

DeepSeek does not provide a verified public general destination-CIDR list for routing all web chat and API traffic. Broad cloud-provider ranges are intentionally excluded to avoid routing unrelated services.

## Updating
The GitHub Actions workflow runs daily and supports manual dispatch. It fails rather than publishing an empty or implausibly small result.
