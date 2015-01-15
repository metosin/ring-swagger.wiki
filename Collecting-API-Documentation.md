# Collecting API Documentation

## Swagger 2.0

Swagger defines a [JSON Schema](https://github.com/swagger-api/swagger-spec/tree/master/schemas/v2.0) for presenting the web api documentation. To be more Clojure-friendly, ring-swagger provides a [Prismatic Schema](https://github.com/Prismatic/schema) presentation of that Schema, the [`ring.swagger.swagger2-schema/Swagger`](https://github.com/metosin/ring-swagger/blob/master/src/ring/swagger/swagger2_schema.clj) and a conversion utilities to transform the data into valid Swagger JSON Schema form.

### Steps

1. Write code that collects the api routes, input & output data models and other metadata into the defined schema form & validate the results against the `Swagger`-schema.
  - Check out the [samples](https://github.com/metosin/ring-swagger/blob/master/test/ring/swagger/swagger2_test.clj)
  - See also real sample adapter from [fnhouse-swagger](https://github.com/metosin/fnhouse-swagger/blob/master/src/fnhouse/swagger2.clj) with [tests](https://github.com/metosin/fnhouse-swagger/blob/master/test/fnhouse/swagger2_test.clj)

2. Create handlers for the needed Swagger artifacts:
  - You need to server `swagger.json` via `ring.swagger.swagger2/swagger-json`: consumes the `Swagger`-schema data and outputs Swagger JSON Schema form
  - *(optionally)* One can also server packaged `swagger-ui` via `ring.swagger.ui/swagger-ui` (the ring handler) or `ring-swagger.ui/wrap-swagger-ui` (middleware)

3. Verify that the generated Swagger JSON validates against the Swagger JSON Schema (the `Swagger` Schema is NOT 100% representation of the JSON Schema, just a pragmatic loose subset of it)
  - **TODO** Publish the embedded JSON Schema Validator for this
  - See [the samples](https://github.com/metosin/ring-swagger/blob/master/test/ring/swagger/swagger2_test.clj)

3. Publish you new adapter

4. Pull Request to list your adapter here and in the [swagger-spec pages](https://github.com/swagger-api/swagger-spec#clojure)

## Swagger 1.2

The old spec, with separate [Resource listing](https://github.com/swagger-api/swagger-spec/blob/master/versions/1.2.md#51-resource-listing) and [Api declarations](https://github.com/swagger-api/swagger-spec/blob/master/versions/1.2.md#52-api-declaration).

Example adapter found in the [fnhouse-swagger](https://github.com/metosin/fnhouse-swagger/blob/master/src/fnhouse/swagger.clj) project.

## Need help?

If you need help in adoption, open on issue on GitHub, or ping us directly (mention `ring-swagger` at #clojure on Freenode or email to firstname.lastname@metosin.fi)

