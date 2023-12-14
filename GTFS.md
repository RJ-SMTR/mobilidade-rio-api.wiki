## Estações multimodais
Em construção...

## GTFS estático

Explicações teóricas relevantes para este projeto

### Trips

#### Trips redundantes

"Trips redundantes" significa que são trips redundantes para uma parte da lógica do aplicativo, pois ignoramos a relação entre trips e frequencies (porém na lógica do GTFS elas não são redundantes). São trips que apesar de possuírem um `trip_id` único, podem repetir a combinação dos campos:
- `trip_short_name`
- `service_id`
- `direction_id`
- `shape_id`

Isto ocorre pois essas trips podem ocorrer em horários diferentes (`frequencies.start_time`).

Além da combinação desses 4 campos se repetir, esses campos também podem variar entre si. Pois diferentes `trip_short_name` podem ocorrer em dias diferentes (`service_id`), bem como em sentidos (`direction_id`), trajetórias (`shape_id`) e horários (`frequencies.start_time`) diferentes. Por isso faz sentido cada trip ter um id único mas repetir todos os demais campos da tabela.

Exemplo:

| trip_id | route_id | trip_short_name | service_id | direction_id | shape_id | start_time |
| --- | --- | --- | --- | --- | --- | --- |
| t_exemplo | r_riosul | 518 | s_domingo_regular | 0 | shape_1 | 04:15:00 |
| t_1 | r_riosul | 518 | `s_feriado` | 0 | shape_1 | 04:15:00 |
| t_2 | r_recreio | 518 | s_domingo_regular | `1` | `shape_2` | 04:15:00 |
| t_3 | r_riosul | 518 | s_domingo_regular | 0 | shape_1 | `15:55:00` |
| t_4 | r_urca | `601` | s_domingo_regular | 0 | shape_1 | 04:15:00 |

Portanto, é possível que uma trip varie os 4 campos e também repita os 4 campos por ocorrer em horários diferentes.

## Referências

- Documentação do GTFS: [gtfs.org](https://gtfs.org/)