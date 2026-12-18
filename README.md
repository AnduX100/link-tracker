![LinkTracker — Serverless Click Tracking API by AnduxTech](./LinkTracker_banner.png)

<p align="center"><strong>English</strong> · <a href="./README.es.md">Español</a></p>

# LinkTracker

**A serverless backend for recording link interaction events.**

LinkTracker is an independent portfolio project developed under [AnduxTech](https://github.com/AnduxTech). It explores event ingestion, cloud infrastructure and structured data storage using Python and AWS.

Its purpose is to receive an HTTP request representing a link interaction, associate it with a link identifier and store the event in DynamoDB for subsequent analysis.

> **Project status:** Development prototype. The implementation and infrastructure configuration are present in this repository; a running public deployment, passing tests and production readiness have not been verified.

## Implemented scope

- HTTP endpoint for recording click events.
- Python Lambda handler using Boto3 to write records to DynamoDB.
- Event timestamps and link identifiers.
- DynamoDB composite primary key and a secondary index organized by URL.
- Per-item expiration timestamps and an enabled DynamoDB TTL configuration.
- Infrastructure defined with Serverless Framework and AWS CloudFormation.
- Function IAM permission limited to writing items in the project's DynamoDB table.

The current endpoint records events when invoked and responds with JSON. It does not redirect visitors, shorten URLs, automatically detect clicks on external pages or provide an analytics dashboard.

## Architecture

```mermaid
flowchart TD
    A["Client or test request"] -->|"GET /track"| B["Amazon API Gateway<br/>HTTP API"]
    B --> C["AWS Lambda<br/>Python 3.11"]
    C -->|"PutItem via Boto3"| D[("Amazon DynamoDB<br/>Clicks table")]
    C -->|"JSON response"| B
    B -->|"HTTP response"| A
    D --- E["URL secondary index"]
    D --- F["TTL expiration"]
```

The diagram represents the resources and request flow described in the source files, not an independently verified live deployment.

## Technology stack

| Component | Technology |
| --- | --- |
| Language | Python 3.11 |
| AWS SDK | Boto3 |
| HTTP entry point | Amazon API Gateway (HTTP API) |
| Compute | AWS Lambda |
| Storage | Amazon DynamoDB |
| Infrastructure as code | Serverless Framework v3 · CloudFormation |

## Infrastructure configuration

The [serverless.yml](./serverless.yml) file defines the following settings.

| Parameter | Configured value |
| --- | --- |
| Service | `link-tracker` |
| Default stage | `dev` |
| AWS Region | `us-east-1` |
| Lambda memory | 256 MB |
| Lambda timeout | 6 seconds |
| DynamoDB billing mode | `PAY_PER_REQUEST` |
| Default table name | `link-tracker-dev-clicks` |
| Expiration period | 90 days |
| Handler | `handler.track_click` |

Table naming depends on the service and deployment stage. The function receives `TABLE_NAME` and `TTL_DAYS` through environment variables.

## API reference

### Record an event — `GET /track`

| Query parameter | Behavior |
| --- | --- |
| `url` | Link URL. The current handler strips surrounding whitespace but does not validate the value. Use a nonempty URL because this attribute is also a secondary-index key. |
| `linkId` | Link identifier. The handler uses `default` if omitted or blank. |

Illustrative request using a placeholder endpoint and synthetic data:

```text
GET /track?linkId=demo-01&url=https%3A%2F%2Fexample.com%2Fdemo
```

The handler returns HTTP 200 after a successful write, with a response shaped like the example below. This is an illustrative response, not a captured test result.

```json
{
  "ok": true,
  "linkId": "demo-01",
  "url": "https://example.com/demo",
  "storedAt": "2026-01-01T12:00:00Z"
}
```

The existing function has no dedicated error-handling branch for invalid requests or database failures. Validation and explicit error responses remain planned improvements.

## Data model

The handler builds items with the following attributes.

| Attribute | Purpose |
| --- | --- |
| `pk` | Partition key: `LINK#<linkId>` |
| `sk` | Sort key: `TS#<epoch_milliseconds>` |
| `url` | Submitted URL |
| `userAgent` | User-Agent header, when available |
| `ip` | Source IP reported in the request context |
| `ttl` | Expiration timestamp in Unix seconds |

The global secondary index `url-index` uses `url` as its partition key and `sk` as its sort key, with all attributes projected. The current handler does not expose a query or analytics endpoint.

The infrastructure enables TTL on the `ttl` field. The default expiration is 90 days; physical deletion occurs asynchronously and may happen later.

## Repository structure

```text
link-tracker/
├── handler.py               # Lambda handler and event storage
├── serverless.yml           # AWS resources and function configuration
├── requirements.txt         # Python dependencies
├── .gitignore               # Local file exclusions
├── LinkTracker_banner.png   # AnduxTech project banner
├── README.md                # English documentation
└── README.es.md             # Spanish documentation
```

## Development setup

The repository declares Serverless Framework major version 3. The following commands are proposed for reviewing the project; they have not been executed against this repository.

Prerequisites: Git, Python 3.11, Node.js/npm, a compatible Serverless Framework v3 installation and a properly configured AWS development identity if AWS variables need to be resolved. Use a separate development account or role and never commit credentials.

```bash
git clone https://github.com/AnduX100/link-tracker.git
cd link-tracker
python -m venv .venv
```

Activate the environment:

- Windows PowerShell: `.\.venv\Scripts\Activate.ps1`
- Linux/macOS: `source .venv/bin/activate`

```bash
python -m pip install -r requirements.txt
npx serverless@3 --version
npx serverless@3 package --stage dev --region us-east-1
```

Review the generated deployment package and resolved infrastructure before attempting any AWS deployment. The current package configuration includes the handler and requirements file; confirm that all runtime dependencies are available in the target Lambda environment.

**Public deployment is not recommended until the validation and privacy items below have been addressed.** An AWS deployment can create billable resources, and an accessible tracking endpoint can incur costs as requests accumulate. No active endpoint is published here.

## Security, privacy and known limitations

- Validate URL input and limit accepted size and format. Empty strings are invalid as DynamoDB index keys.
- The current code collects source IP and user-agent data and logs the complete item. Minimize collection, avoid logging sensitive values, and use only synthetic data for demonstrations.
- The current HTTP route has no configured authorizer; the permissive CORS policy does not provide authentication. Review access controls and abuse prevention before public use.
- The current sort key uses millisecond timestamps; simultaneous events for the same link could share the same key and overwrite one another. Consider adding a unique event identifier.
- Verify dependency packaging, error handling, IAM settings, log retention and deployment behavior.

## Roadmap

- [ ] Validate and normalize request parameters.
- [ ] Add structured error responses and privacy-preserving logging.
- [ ] Minimize stored personal data and define appropriate retention settings.
- [ ] Add unique event identifiers and automated tests.
- [ ] Evaluate access controls and rate limits.
- [ ] Implement read-only aggregation endpoints and optional analytics visualization.
- [ ] Verify deployment and publish a safe demonstration.

## Technical references

- [AWS Lambda](https://docs.aws.amazon.com/lambda/)
- [HTTP APIs in Amazon API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api.html)
- [DynamoDB PutItem API](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_PutItem.html)
- [DynamoDB TTL](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html)
- [Serverless Framework — package](https://www.serverless.com/framework/docs/providers/aws/cli-reference/package)

## Author

**Jorge Alejandro Marín Gallego** (Alejandro Marín) · Colombia  
Founder of [AnduxTech](https://github.com/AnduxTech).

[GitHub profile](https://github.com/AnduX100) · [AnduxTech](https://github.com/AnduxTech)

<p align="center"><sub>AnduxTech · From Circuits to Code.</sub></p>
