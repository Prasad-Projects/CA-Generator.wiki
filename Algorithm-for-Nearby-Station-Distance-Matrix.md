### Function search
**Inputs: city_name**

**Output: search_results**
```
if(results_exists_in_database?)
  return results_from_database
else
  stations = get_stations(city)
  station_sets = chunk_into_sets(stations, 10)
  distance_matrix = get_distance_matrix(station_sets)
  persist_data(distance_matrix)
``` 
***
### Function get_station
**Inputs: city_name**

**Outputs: stations**
```
return stations_from_db_where(address['city'] = city_name)
```
***
### Function get_distance_matrix
**Inputs: city_name**

**Outputs: distance_matrix**
```
Map(origins in station_sets,  get_single_set_matrix(origins, station_sets))
```
***

### Function get_single_set_matrix
**Inputs: origins, station_sets**

**Outputs: single_set_distance_matrix**
```
Map(destinations in station_sets, api_call(origins, destinations))
```

