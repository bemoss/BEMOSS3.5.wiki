[Back to Developer Resources](https://github.com/bemoss/bemoss_os/wiki/Developer%20Resources) 

UI reads data stored in Cassandra database for a particular device and displays it in the corresponding device's historical data page. The time series data is stored for each device in a separate table named after its agent id in a common keyspace. The UI makes a database call (using the cassandraAPI), to retrieve data from that table.
[Back to Developer Resources](https://github.com/bemoss/bemoss_os/wiki/Developer%20Resources)

