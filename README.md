# green.search.api.ch.gov.uk

The green version of the Search API queries the alphabetical search index in OpenSearch to retrieve company information. 
It also supports creating, updating, and deleting company records within the index. 
The service integrates with the alphakey service to generate search keys used for alphabetical company searches.

## Requirements

- [Java 21](https://www.oracle.com/java/technologies/downloads/#java21)
- [Maven](https://maven.apache.org/download.cgi)
- [Git](https://git-scm.com/downloads)
- An OpenSearch endpoint and an alphakey service for search requests

## Getting started

1. Configure the environment variables below.
2. Build the application:

   ```sh
   mvn package -DskipTests
   ```

3. Start the application:

   ```sh
   java -jar target/green.search.api.ch.gov.uk-unversioned.jar
   ```

The application uses the `/green` context path. Run `mvn test` to execute the
tests.

## Environment variables

The following variables are used by the alphabetical search functionality.
Required variables are read when the relevant functionality is used unless
otherwise noted.

| Name | Description | Required | Default |
|---|---|---|---|
| `ALPHABETICAL_SEARCH_URL` | OpenSearch endpoint, in the form `http://host:port` or `https://host`. Read when the OpenSearch client is created. | Yes | None |
| `ALPHABETICAL_SEARCH_INDEX` | Name of the alphabetical search index. | Yes | None |
| `ALPHAKEY_SERVICE_URL` | Alphakey service endpoint; the service adds the `name` query parameter. | Yes, for searches | None |
| `ALPHABETICAL_SEARCH_RESULT_MAX` | Default search result size and size used by relevant OpenSearch queries. | Yes, for searches | None |
| `MAX_SIZE_PARAM` | Maximum accepted value of the search `size` parameter. | Yes, for searches | None |
| `ALPHABETICAL_FALLBACK_QUERY_LIMIT` | Maximum number of fallback iterations when no search result is found. | Yes, for fallback searches | None |
| `USE_AWS_SIGV4` | Enable AWS SigV4 signing for OpenSearch requests. When enabled, the AWS SDK default credentials and region provider chains are used. | No | `false` |
| `OTEL_LOG_ENABLED` | Enables the configured OpenTelemetry integration. | No | `false` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | Base OTLP HTTP endpoint for configured log, trace and metric exports. | No | `http://localhost:4318` |

## Endpoints

Paths include the `/green` context path.

| Method | Path | Description |
|---|---|---|
| GET | `/green/alphabetical-search/companies` | Search for companies in alphabetical order. |
| PUT | `/green/alphabetical-search/companies/{company_number}` | Insert or update a company in the alphabetical search index. |
| DELETE | `/green/alphabetical-search/companies/{company_number}` | Delete a company from the alphabetical search index. |
| GET | `/green/search/healthcheck` | Return the service health status. |

The search endpoint requires the `q` query parameter and an `X-Request-ID`
header. It also accepts optional `size`, `search_before` and `search_after`
parameters. The PUT and DELETE endpoints require an internal API-key identity.
For PUT requests, the company number in the path must match the company number
in the company profile request body.
