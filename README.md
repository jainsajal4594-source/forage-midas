# Midas Core – JPMC Forage Project

This project is part of the **JPMC Advanced Software Engineering Virtual Experience** on Forage.

## Overview
Midas Core is a Spring Boot application that:
- Consumes transactions from Kafka
- Validates and stores transactions in an H2 database
- Integrates with an Incentives API
- Exposes a REST API to query user balances

## Technologies Used
- Java
- Spring Boot
- Apache Kafka
- H2 Database
- REST APIs
- Maven

## Features Implemented
- Kafka Listener for incoming transactions
- Transaction validation and persistence
- Incentive API integration
- Balance REST endpoint (`/balance`)
- Embedded Kafka and H2 for testing

## How to Run
```bash
mvn clean install
mvn spring-boot:run

## Author
Sajal Jain  
JPMC Advanced Software Engineering Virtual Experience (Forage)
