### Página principal

API Root com todos os endpoints disponíveis

### Pontos

Endereço: `/gtfs/`

Todos os endpoints estão no endereço `/gtfs`.

#### stops

Endereço: `/gtfs/stops/`

Parâmetros:

* `stop_code` - Filtra por 1 ou mais stop_code
  * Uso: `stop_code=1,2,3`
  * Exemplo real: <http://localhost:8010/gtfs/stops/?stop_code=1K84,1EBQ>

* `stop_name` - Filtra por 1 ou mais stop_name, não diferencia maiúsculas de minúsculas
  * Uso: `stop_name=AB,cd,Ef`
  * Exemplo real: <http://localhost:8010/gtfs/stops/?stop_name=term,AVen>

* `stop_id` - Filtra por 1 ou mais stop_id
  * Uso: `stop_id=1,2,3`
  * Exemplo real: <http://localhost:8010/gtfs/stops/?stop_id=2028O00023C0,5144O00512C9>

#### stop_times

Endereço: `/gtfs/stop_times`

Parâmetros:

* `trip_id` - Filtra por 1 ou mais trip_id
  * Uso: `trip_id=1,2,3`
  * Exemplo real: <http://localhost:8010/gtfs/stop_times/?trip_id=O0041CAA0AIDU01,O0309AAA0AVDU01>

* `stop_id` - Filtra por 1 ou mais stop_id
  * Uso: `stop_id=1,2,3`
  * Funcionamento:
    * Se o stop não possuir filhos (`location_type`=0), retorna apenas ele mesmo.
      * Exemplo real: <http://localhost:8010/gtfs/stop_times/?stop_id=2028O00023C0,5144O00512C9>
    * Se o stop for `parent_station` de alguém (`location_type`=1), retorna apenas seus filhos.
      * Exemplo real: <http://localhost:8010/gtfs/stop_times/?stop_id=4128O00169P0,5144O00487P9>
    * ⚠️ Por enquanto não é possível pesquisar por `stop_id` e seus filhos ao mesmo tempo. O primeiro item deste parâmetro valerá para os demais.

* `stop_id__all` - Filtra por 1 ou mais stop_id, onde as trips combinam com todos os stops passados.
  > **Por exemplo:**  
  > Se stop_id__all = `1`, `2`, `3` retorna as ips > `a`, `b`.  
  > **O resultado será:**
  > | stop_id | trip_id |
  > | --- | :--|
  > |1|a|
  > |1|b|
  > |2|a|
  > |2|b|
  > |3|a|
  > |3|b|
  * Uso: `stop_id__all=1,2,3`
  * Exemplo real: <http://localhost:8010/gtfs/stop_times/?stop_id__all=2028O00023C0,5144O00512C9>

* É possível combinar todos os parâmetros acima.
  * Exemplo: `trip_id=a,b&stop_id=1,2,3&stop_id__all=2,3,4`
  * Exemplo real: <http://localhost:8010/gtfs/stop_times/?trip_id=O0041CAA0AIDU01,O0309AAA0AVDU01&stop_id=2028O00023C0,5144O00512C9>