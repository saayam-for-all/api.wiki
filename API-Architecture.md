# Saayam REST-API Architecture

## API Guidelines
* Every **GET API** should support **pagination** to ensure that only the required data is fetched and sent to the client. Data fetching can be controlled using the JDBC API to manage the volume of data retrieved. APIs should avoid overloading the client with excessive data to prevent performance issues.

## Other Important Guidelines
* No one should use generic database queries such as SELECT * FROM <tablename>, especially since the database will contain millions or billions of records. Micro-services should implement strict controls over the data being queried to ensure efficient data management and reduce strain on the system.