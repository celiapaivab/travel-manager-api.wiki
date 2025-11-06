# Missão 1 - Registro de usuário com strings longas

* **Data e Hora do Início:** 06/11/25 - 14:37 
* **Nome do Testador:** Celia Bruno
* **Módulo:** Registro de Usuário

## Test Charter
  - **Explore** o endpoint de registro  
  - **Com** heurística de teste de Strings longas  
  - **Para descobrir** como o sistema lida com usernames e senhas contendo mais de 256 caracteres.

## Tamanho da Sessão
10 minutos

## Notas*
- (I) String com 256 caracteres: `LoremipsumdolorsitametconsecteturadipiscingelitSeddoeiusmodtemporincididuntutlaboreetdoloremagnaaliquaUtenimadminimveniamquisnostrudexercitationullamcolaborisnisiutaliquipexeacommodoconsequatDuisauteiruredolorinreprehenderitinvoluptate`
- (R) O sistema pode não validar o tamanho acima do máximo permitido para campos de entrada (username e password)

## Defeitos
- Permite registrar username com 256 caracteres.
- Permite registrar senha com 256 caracteres.
- Permite registrar username e senha com 256 caracteres.

## Perguntas
- Qual é o limite máximo foi considerado para username e password?
