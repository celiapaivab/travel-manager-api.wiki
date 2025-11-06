# Missão 4 - Registro de usuário com números

* **Data e Hora do Início:** 06/11/25 - 16:26
* **Nome do Testador:** Celia Bruno
* **Módulo:** Registro de Usuário

## Test Charter
  - **Explore** o endpoint de login  
  - **Com** heurística de teste de Entrada Numérica
  - **Para descobrir** como o sistema lida com usernames e senhas contendo apenas números

## Tamanho da Sessão
10 minutos

## Notas*
- (I) Entrada numérica: `123456`
- (R) Ausência de validação de tipo antes da criptografia.

## Defeitos
- É permitido registrar username com entrada do tipo número
- Não é permitido registrar senha do tipo número, mas é retornado erro `500 Internal Server Error`
- Não é permitido registrar senha do tipo número, mas é retornado erro `500 Internal Server Error`

## Perguntas
- Backend deveria validar o tipo de dado antes da criptografia?
