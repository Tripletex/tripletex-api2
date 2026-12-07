# Tripletex API 2

## Resources

- [OpenAPI documentation](https://tripletex.no/v2-docs) (Always up-to-date!)
- [Test environment](https://api-test.tripletex.tech) (Self-service creation of integration test accounts)
  - [Register new test integration](https://api-test.tripletex.tech/execute/integrationEnvironment?site=en)
- [Changelog](changelog.md)
- [Frequently asked questions](FAQ.md)
- [API2 Homepage](https://developer.tripletex.no/)

## Documentation

- [General](https://developer.tripletex.no/docs/documentation/)
- [Webhooks](docs/webhooks)
- [Checksum](examples/bash/checksum)

## Code examples

- [Partner integration starter](https://github.com/Tripletex/tripletex-partner-integration-starter): connect a customer's company to your [partner integration](https://developer.tripletex.no/docs/documentation/partner-integrations/).

The Bash, Java and Python examples sign in with a consumer token and an employee token, the [legacy login flow](https://developer.tripletex.no/docs/documentation/consumer-token-integrations/).

- [Bash (shell script)](examples/bash)
  - [Simple authentication use-case](examples/bash/authentication/example.sh)
  - [Checksum](examples/bash/checksum)
- [Java (swagger code-gen)](examples/java-gradle)
  - [Order use-case](examples/java-gradle/order)
  - [Token use-case](examples/java-gradle/token)
- [JSON payload examples](examples/json/README.md)
  - [Travel expense example payloads](examples/json/travelExpense.md)
  - [Employee example payloads](examples/json/employee.md)
  - [Customer example payloads](examples/json/customer.md)
  - [Supplier example payloads](examples/json/supplier.md)
  - [Company example payloads](examples/json/company.md)
- [Python](examples/python)

## Tripletex API Meetup

[Tripletex API Meetup on meetup.com](https://www.meetup.com/Tripletex-API-Meetup)

### Presentations

- [March 2018 – API Meetup v1](https://jrtm.github.io/tripletex-talks/best-practices.html)
- [October 2018 – API Meetup v2](https://jrtm.github.io/tripletex-talks/meetup-oct2018.html)
- [January 2020 – API Meetup v3](https://github.com/Tripletex/tripletex-api2/raw/master/assets/api-meetup-v3.pdf)
