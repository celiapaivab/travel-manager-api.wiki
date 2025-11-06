# Missão 3 - Registro de usuário com caracteres especiais

* **Data e Hora do Início:** 06/11/25 - 14:55 
* **Nome do Testador:** Celia Bruno
* **Módulo:** Registro de Usuário

## Test Charter
  - **Explore** o endpoint de registro  
  - **Com** heurística de teste de Caracteres especiais  
  - **Para descobrir** como o sistema lida com usernames e senhas contendo caracteres especiais inválidos.

## Tamanho da Sessão
10 minutos

## Notas*
- (I) String com caracteres especiais inválidos: `!@#$%^`
- (R) Sistema não deve validar corretamente caracteres especiais, pois abre brechas de segurança.

## Defeitos
- É possível registrar username com caracteres especiais inválidos.
- É possível registrar senha com caracteres especiais inválidos.
- É possível registrar username e senha com caracteres especiais inválidos.

## Perguntas
- Foi definido quais caracteres especiais são permitidos ou proibidos para username e senha?
