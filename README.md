# Shopping Application Microservices

Spring Boot microservices sample built around Eureka service discovery, an API gateway, an authentication service, and a product service.

## Services

- `EurekaDemo`: service registry on port `8787`
- `ApiGateway`: reactive gateway on port `9100`
- `UserAuthenticationService`: MySQL-backed auth service on port `8084`
- `UserProductService`: MongoDB-backed product service on port `8081`

## Local Setup

1. Install Java 11 and Maven.
2. Start MySQL and MongoDB locally.
3. Copy `.env.example` to `.env` and adjust values for your machine.
4. Run the services in this order:
   - `EurekaDemo`
   - `UserAuthenticationService`
   - `UserProductService`
   - `ApiGateway`

## Configuration

The applications now read their ports, Eureka URL, and database credentials from environment variables with safe local defaults.

Key variables:

- `EUREKA_SERVER_PORT`
- `APIGATEWAY_SERVER_PORT`
- `AUTH_SERVER_PORT`
- `AUTH_DATASOURCE_URL`
- `AUTH_DATASOURCE_USERNAME`
- `AUTH_DATASOURCE_PASSWORD`
- `PRODUCT_SERVER_PORT`
- `PRODUCT_MONGODB_DATABASE`
- `PRODUCT_MONGODB_URI`
- `EUREKA_DEFAULT_ZONE`

## Notes

- Do not commit real secrets to the repository.
- `.env` is ignored by Git; keep local values there if you prefer a file-based workflow.
- If you change the defaults, update both the `.env.example` file and this README.