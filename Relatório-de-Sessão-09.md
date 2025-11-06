# Missão 9 - Edição de destino com status inválido

* **Data e Hora do Início:** 06/11/25 - 19:19 
* **Nome do Testador:** Celia Bruno
* **Módulo:** Registro de Destino

## Test Charter
  - **Explore** o endpoint de registro de destino  
  - **Com** heurística de teste do tipo abordagem contrária  
  - **Para descobrir** como o sistema reage ao tentar atualizar um destino com status inválido.

## Tamanho da Sessão
30 minutos

## Notas*
- (I) Testes realizados com status: `"done"`, `"planned"`, `"1234"`, `1234`, `False`, `[]`, `{}` → todas retornaram 400 - "message": "Status inválido"
- (I) Teste realizado com status `""` retornou 400
- (R) Inconsistência nos dados de status pode comprometer filtros baseados no status do destino.

## Defeitos
- É possível atualizar um destino com status vazio, retornando 200 OK, quando deveria retornar 400 Bad Request, já que o campo é obrigatório.

## Perguntas
- Há diferença de regra entre a criação e a atualização de destinos em relação ao item status?
