# Hoen Scanner — Microservice (Skyscanner Forage task)

## Project description
Hoen Scanner is a small Dropwizard-based HTTP microservice that responds to POST `/search`
requests with a combined list of rental cars and hotels for an exact city match.
Data is static and loaded from JSON files in `src/main/resources`.

Purpose: demonstrate a working backend microservice (build → run → test) for the Skyscanner Forage task.

## Quick facts
- Framework: Dropwizard 4 (beta referenced in `pom.xml`)
- Language: Java (source/target = 11)
- Build: Maven
- Runtime port: `8080` (Dropwizard default; see `config.yml`)
- Data: `src/main/resources/rental_cars.json`, `hotels.json` (static)

## Requirements
- Java 11 (OpenJDK 11+) installed and on `PATH`
- Maven 3.x installed and on `PATH`
- Network: local loopback (for testing with curl/Postman)

## Build
From repository root (where `pom.xml` lives):

```bash
mvn package
```
The shade plugin produces a runnable jar in target/. Example:
````
ls -1 target/*.jar
# e.g. target/hoen-scanner-1.0-SNAPSHOT.jar
````
## Run (Dropwizard)

Run the server with the provided config.yml:

```
java -jar target/hoen-scanner-1.0-SNAPSHOT.jar server config.yml
```
If the artifact name differs, use the actual jar name shown by 
```
ls target/*.jar.
```
config.yml sets logging. Dropwizard will bind to `localhost:8080` by default.

## API — behaviour & contract
### Endpoint
```
POST /search
```
Content-Type: `application/json`

Request body (JSON)
```
{
  "city": "petalborough"
}
```
   
The service matches city by exact equality `(String.equals)` against entries loaded from the JSON files.

Matching is case-sensitive. The shipped dataset uses lowercase city names: petalborough, rustburg, shaleport.

### Response (JSON)

Returns an array of search result objects (may be empty).

Each object contains at least:

        city (string)

        title (string)

        kind — optional / may be absent or null in current dataset

Example response for `{"city":"petalborough"}`:
```
[
  {"city":"petalborough","title":"Speedy's"},
  {"city":"petalborough","title":"Slow Rollers"},
  {"city":"petalborough","title":"Nothin' But Bikes"},
  {"city":"petalborough","title":"Garden Cottage"},
  {"city":"petalborough","title":"Hillside Inn"}
]
```
Files of interest
```
pom.xml
config.yml
src/main/java/com/skyscanner/HoenScannerApplication.java    # app bootstrap, loads JSON
src/main/java/com/skyscanner/SearchResource.java           # /search endpoint
src/main/java/com/skyscanner/Search.java                   # request model
src/main/java/com/skyscanner/SearchResult.java             # response model
src/main/resources/rental_cars.json
src/main/resources/hotels.json
src/main/resources/banner.txt
```
Note: `target/` contains build artifacts and site reports — do not commit the target/ directory to source control.
Run & test (examples)

Using `curl` (no Postman required):

## start the service (background or separate terminal)
```
java -jar target/hoen-scanner-1.0-SNAPSHOT.jar server config.yml

# test
curl -s -X POST http://localhost:8080/search \
  -H "Content-Type: application/json" \
  -d '{"city":"petalborough"}' | jq .
```
If `jq` is not available, remove the `| jq` . to see raw JSON.
## Behavioural notes / gotchas

City match is exact and case-sensitive. Use lowercase values per shipped dataset.

Data is static: modifying `src/main/resources/*.json` and restarting the server will change responses.

No persistent storage, no authentication, no tests included.

No Dockerfile provided. If needed, a Dockerfile can be added that runs `mvn package` and `java -jar`.
