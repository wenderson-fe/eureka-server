# Eureka Server (Service Discovery)

Este projeto é responsável por prover o Service Discovery da arquitetura de microsserviços, utilizando Spring Cloud Netflix Eureka em modo standalone.

O Eureka Server atua como um catálogo central de serviços, permitindo que microsserviços se registrem dinamicamente e descubram uns aos outros sem a necessidade de configurações estáticas de endereço.

## Tecnologias Utilizadas
- Java 17
- Spring Boot
- Spring Cloud Netflix Eureka
- Maven

## Acessando o Dashboard do Eureka
### Após iniciar a aplicação, acesse:
➡️ http://localhost:8081
### No dashboard é possível:
- Visualizar serviços registrados
- Ver instâncias ativas
- Monitorar status (UP / DOWN)