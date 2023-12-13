## Estações multimodais
Em construção...

## GTFS estático

Explicações teóricas relevantes para este projeto

### Trips

#### Trips redundantes

Trips redundantes são trips que apesar de possuírem um `trip_id` único, podem repetir os campos:
- `trip_short_name`
- `service_id`
- `direction_id`
- `shape_id`

Isto ocorre pois trips com as mesmas propriedades (trips redundantes) podem ocorrer em horários diferentes (`frequencies.start_time`).

Em outras palavras, trips com o mesmo `trip_short_name` pode ocorrer em dias diferentes (`service_id`), bem como em sentidos (`direction_id`), trajetórias (`shape_id`) e horários (`frequencies.start_time`) diferentes.

Exemplo:

| trip_id | route_id | service_id | trip_short_name | direction_id | shape_id | start_time |
| --- | --- | --- | --- | --- | --- | --- |
| t_exemplo | r_riosul | s_domingo_regular | 518 | 0 | shape_1 | 04:15:00 |
| t_1 | r_riosul | s_domingo_regular | 518 | 0 | shape_1 | 04:15:00 |
| t_2 | r_recreio | s_domingo_regular | 518 | **1** | **shape_2** | 04:15:00 |
| t_3 | r_riosul | s_domingo_regular | 518 | 0 | shape_1 | **15:55:00** |
| t_4 | r_riosul | **s_feriado** | 518 | 0 | shape_1 | 04:15:00 |
| t_diferente | r_urca | s_domingo_regular | **601** | 0 | shape_3 | 04:15:00 |

Portanto, é possível que uma trip varie os 4 vampos e também repita os 4 campos por ocorrer em horários diferentes.

## Referências

- Documentação do GTFS: [gtfs.org](https://gtfs.org/)