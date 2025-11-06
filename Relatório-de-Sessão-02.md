# Missão 2 - Registro de usuário com caracteres asiáticos

* **Data e Hora do Início:** 06/11/25 - 14:48 
* **Nome do Testador:** Celia Bruno 
* **Módulo:** Registro de Usuário

## Test Charter
  - **Explore** o endpoint de registro  
  - **Com** heurística de teste de Caracteres asiáticos  
  - **Para descobrir** como o sistema lida com usernames e senhas contendo dados como caracteres asiáticos.

## Tamanho da Sessão
10 minutos

## Notas*
- (I) String com caracteres asiáticos: `漢字語日韓文`
- (R) O sistema deve tratar corretamente caracteres fora do padrão ASCII.

## Defeitos
- É possível registrar username com caracteres asiáticos.
- É possível registrar senha com caracteres asiáticos.
- É possível registrar username e senha com caracteres asiáticos.

## Perguntas
- O sistema possui restrições explícitas quanto a caracteres especiais aceitos em username e senha?