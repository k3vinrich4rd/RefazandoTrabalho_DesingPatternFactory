# Design Pattern Factory (refazendo o trabalho)
> 📘 Repositório de estudo · programa Catalisa · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

## O que pratiquei aqui
- Refazer o exercício de pagamentos aplicando o padrão Factory Method (`PagamentoFactory` escolhe `PagamentoEmDia` ou `PagamentoEmAtraso`)
- API em camadas: `PagamentoController`, `PagamentoService`, `PagamentoRepository`
- Entidade `PagamentoModel` persistida em PostgreSQL

## Stack
- Java 11 · Spring Boot 2.7.3 · Spring Data JPA · PostgreSQL · Lombok · Maven

## Como rodar
Suba um PostgreSQL em `localhost:5432` com o banco `cliente` (usuário e senha em `src/main/resources/application.properties`) e rode:
```bash
./mvnw spring-boot:run
```
Para os testes: `./mvnw test`.

## Por onde começar a ler
- [`src/main/java/testandoConhecimentos/pagamentoRecebimentoPatternFactory/model/pagamentos/PagamentoFactory.java`](src/main/java/testandoConhecimentos/pagamentoRecebimentoPatternFactory/model/pagamentos/PagamentoFactory.java) — a fábrica
- [`src/main/java/testandoConhecimentos/pagamentoRecebimentoPatternFactory/service/PagamentoService.java`](src/main/java/testandoConhecimentos/pagamentoRecebimentoPatternFactory/service/PagamentoService.java) — regras
- [`src/main/java/testandoConhecimentos/pagamentoRecebimentoPatternFactory/controller/PagamentoController.java`](src/main/java/testandoConhecimentos/pagamentoRecebimentoPatternFactory/controller/PagamentoController.java) — endpoints

## O que eu faria diferente hoje
- Comparar com a versão completa em `TrabalhoDesignPattern_Factory` e cobrir a escolha da implementação com testes.
- Validar toda entrada com Bean Validation (`@Valid` + mensagens claras) já nos DTOs.
