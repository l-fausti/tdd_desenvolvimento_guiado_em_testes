# tdd_desenvolvimento_guiado_em_testes

## Calculadora TDD

Implementação de uma calculadora em .NET Core 3.1, desenvolvida com testes automatizados usando xUnit.

### Funcionalidades

- Soma, subtração, multiplicação e divisão de números inteiros.
- Exceção `DivideByZeroException` para tentativas de divisão por zero.
- Histórico das três operações mais recentes, incluindo resultado e data informada na criação da calculadora.

### Testes

O projeto `TesteTdd` cobre os cálculos com diferentes entradas, a divisão por zero e a limitação do histórico a três registros.

Para executar os testes:

```bash
dotnet test