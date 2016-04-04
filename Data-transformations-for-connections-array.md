# Data


## Trains & Railway Stations
We have from parsing of the IRCTC schedule HTML files, a list of all departure stations, arrival stations, slips, train_ids etc.
The first script was responsible for parsing the slips data and attaching to the main table.

We initially have StationsInfo with the following schema:
```
StationInfo:
  `id` int AUTO_INCREMENT
  `Station_Name` varchar
  `Station_Code` varchar
```
We also have 3 tables that contain the Trains information.

* **TrainDaysInfo**
* **TrainInfo**
* **TrainschdInfo**

The schema for the tables are as follows
```
TrainDaysInfo:
  `Train_Num` int
  `Week_Days` varchar

TrainInfo:
  `id` int 
  `Station_Name` varchar
  `Station_Code` varchar

TrainschdInfo:
  `train_num` int 
  `train_name` varchar
  `src` varchar
  `dest` varchar
```
The first does the job of fetching all slip ids from the HTML files and add it to the TrainschdInfo.

We need to generate a master stations list and geocode all stations.
We begin by creating a master stations list, table station_details that includes schema for storing all railway, bus and airport sources and destinations.
```
TrainschdInfo:
  `id` int Auto_Increment
  `station_name` varchar 
  `mode` varchar
  `address` varchar
  `results` varchar
```
The following code + pseudocode shows the creation of a master list from the existing train info.


```
defmodule StationDetails do 

  def fetch_stations do
    {:ok, p} =  Mariaex.Connection.start_link(database)
    0..3607
    |> Enum.chunk(300, 300, [])
    |> Enum.map(fn x -> transfer_data(x, p) end)
    
  end

  def transfer_data(range, p) do
    ids = Enum.join(range, ", ")
    {:ok, result} = Mariaex.Connection.query(p, "SELECT * FROM StationInfo WHERE id in (#{ids})")
    {:ok, p2} =  Mariaex.Connection.start_link(database)
    result
    |> Map.get(:rows)
    |> Enum.map(fn x -> save_in_p2(x, p2) end)
  end

  def save_in_p2(data, p2) do
   IO.inspect data
   [_, station_name, station_code, station_address, _] = data
   x = Mariaex.Connection.query(p2, "INSERT INTO station_details (station_name, mode, address) VALUES ('#{station_name}', 'train', '#{station_address}')")
   IO.inspect x
   station_name
  end
end
```

## Bus and Bus Stations

We have two sets of data to fetch the bus stations.
One being the master schedule list for buses. 
The schema for the schedule list is as follows:
```
TrainschdInfo:
  `id` int Auto_Increment
  `src_name` int 
  `dest_name` int
  `bus_route_id` varchar
  `bus_start_time` varchar
  `bus_end_time` varchar
  < and few other meta data>
```

We can also fetch the bus stations by creating an entry for each of the railway stations, using the search query, `#{Station Name} Bus Station`

We will later take care of duplicate entries for any given station, if any, while generating the OMT and connections array.


```
def fetch_bus_stations do
  {:ok, p} =  Mariaex.Connection.start_link(username: "root", password: "mmtp123", database: "mmtp")
  {:ok, result} = Mariaex.Connection.query(p, "SELECT DISTINCT dest_name, stop_address FROM mytable")
  result
  |> Map.get(:rows)
  |> Enum.map(fn x -> transfer_bus_data(x, p) end)
end

def transfer_bus_data(row, p) do
 [station_name, station_address] = row
 x = Mariaex.Connection.query(p, "INSERT INTO station_details (station_name, mode, address) VALUES ('#{station_name}', 'bus', '#{station_address}')")
end

```


We fetch the other set of Bus Stations using the following code.

```
def lone_stations do
 {:ok, p} =  Mariaex.Connection.start_link(username: "root", password: "mmtp123", database: "mmtp")
 {:ok,result} = Mariaex.Connection.query(p, "SELECT COUNT(*) FROM station_details  WHERE results IS NULL AND mode ='train'")
 count = result |> Map.get(:rows) |> Enum.at(0) |> Enum.at(0)
 per_page = 300
 total_pages = div(count,per_page) + 1
 (0..total_pages-1)
 |> Enum.map(fn x -> get_batch(per_page, x) end)
 |> Enum.map(fn x -> get_bus_stop(p, x) end)
end

def get_batch(per_page, page_number) do
 limit = per_page
 offset = page_number * limit
 {:ok, p} =  Mariaex.Connection.start_link(username: "root", password: "mmtp123", database: "mmtp")
 {:ok,result} = Mariaex.Connection.query(p, "SELECT * FROM station_details WHERE results IS NULL AND mode = 'train' LIMIT #{limit} OFFSET #{offset}")
 result |> Map.get(:rows) 
end

def get_bus_stop(p, x) do
 x 
 |> Enum.filter(fn y ->!String.contains?("#{inspect y}", "error") && !(String.contains?("#{inspect y}", "ZERO")) end)
 |> Enum.map(fn y -> query_bus_stop(p, y) end)
 |> Enum.filter(fn y -> !String.contains?("#{inspect y}", "ZERO") end)
 |> Enum.filter(fn y ->!String.contains?("#{inspect y |> Enum.at(1)}", "error") && String.contains?("#{inspect y |> Enum.at(1)}", "results") end)
 |> Enum.map(fn z -> get_data(z, p) end)
end

def query_bus_stop(p, station) do
 [id, name, "train", results, nil ] = station
 {:ok,result} = Mariaex.Connection.query(p, "SELECT * FROM station_details WHERE station_name = '#{name}' AND mode = 'bus'")
 bus_stop = result |> Map.get(:rows) |> Enum.at(0)
 [station, bus_stop]
End

def get_data([station, bus_stop], p) do
  parsed_station = [Enum.at(station, 0), Enum.at(station, 3)] 
  parsed_station = [Enum.at(parsed_station, 0), "place_id:#{place_id(Enum.at(parsed_station,1))}"] 
  parsed_bus = [Enum.at(bus_stop, 0), Enum.at(bus_stop, 3)]
  parsed_bus = [Enum.at(parsed_bus, 0), "place_id:#{place_id(Enum.at(parsed_bus,1))}"]
  matrix = get_distance_matrix([parsed_station, parsed_bus])
  {:ok, matrix} = matrix |> List.flatten |> JSON.encode
  station_id = parsed_station |> Enum.at(0)
  bus_id = parsed_bus |> Enum.at(0)
  Mariaex.Connection.query(p, "UPDATE station_details set results = '#{matrix}' WHERE id IN (#{station_id}, #{bus_id})")  
end
```



At this stage we have the following entities in the station_details table

* **Railway Stations, StationInfo, `#{Station Name} #{Station Code}, India`**

* **Bus Stations, Bus Schedule, `#{Bus Source Name} Bus Station`**

* **Bus Stations, station_details, `#{Station Name} Bus Station`**



## Airplanes and Airports

We need to now add all airports to the master station_details. For this we have the Airline schedule data in the table airline.
```
Airline:
  `src` varchar
  `destination` varchar
  `airline` varchar
  `a_id` int
  `timePerDay` varchar
  `start_time` int
  `end_time` int
```
The following code takes care of transferring airport list from the above table to the station_details table.
```
def fetch_airports do
  {:ok, p} =  Mariaex.Connection.start_link(username: "root", password: "mmtp123", database: "mmtp")
  {:ok, result} = Mariaex.Connection.query(p, "SELECT DISTINCT dest_name, stop_address FROM airline")
  result
  |> Map.get(:rows)
  |> Enum.map(fn x -> transfer_airport_data(x, p) end)
end

def transfer_airport_data(row, p) do
 [station_name, station_address] = row
 x = Mariaex.Connection.query(p, "INSERT INTO station_details (station_name, mode, address) VALUES ('#{station_name}', 'airport', '#{station_address}')")
end
```
 
At this stage we have the following entity appended in the station_details table

* **Airports, Airline, `#{Airport Name} Airport`**