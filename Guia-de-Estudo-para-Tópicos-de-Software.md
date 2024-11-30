# Guia de Estudo para Tópicos de Software
## 1. Pirâmides de Testes
Objetivo:
Entender o conceito das pirâmides de testes, como aplicá-las em um projeto e a importância de cada nível de teste.

- Estrutura do Estudo:

1. Introdução aos Testes de Software
* O que são testes de software? Qual a importância deles para a qualidade?
* Tipos de testes: Unitários, de integração, de sistema, end-to-end (E2E).
2. O Que São as Pirâmides de Testes?
* Pirâmide de Testes: Níveis de testes em diferentes camadas (Unitário, Integração, E2E).
* Por que a pirâmide é formada dessa maneira?
* Vantagens de ter uma pirâmide de testes balanceada.
3. Níveis de Testes
* **Testes Unitários:** Foco na validação de funções e métodos isolados.
* **Testes de Integração:** Validar como os componentes do sistema interagem entre si.
* ** Testes de Sistema (E2E):** Garantir que o sistema como um todo funciona corretamente do ponto de vista do usuário final.
4. Ferramentas Populares
* Testes Unitários: JUnit, Mocha, Jest.
* Testes de Integração: TestContainers, Postman, WireMock.
* Testes E2E: Selenium, Cypress, Playwright.
5. Práticas Recomendadas
* Manter uma base de testes unitários grande e com boa cobertura.
* Minimizar a quantidade de testes E2E, pois são mais lentos e frágeis.
6. Exercícios Práticos
* Implementar uma pirâmide de testes simples em um projeto existente.


### Exemplo de Código:

```kotlin
fun helloWorld() {
    println("Hello, World!")
}
