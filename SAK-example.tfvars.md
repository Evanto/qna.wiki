## Environment Variables

Alternatively, each variable of of the .yml file can be set with an environment variable. 
For example, if you want to use an environment variable to set the `name` parameter, you can write it like this: `KAFKA_CLUSTERS_2_NAME`

|Name               	|Description
|-----------------------|-------------------------------
|`KAFKA_CLUSTERS_2_NAME` | Cluster name
|`KAFKA_CLUSTERS_2_BOOTSTRAPSERVERS` 	|Address where to connect 
|`KAFKA_CLUSTERS_2_ZOOKEEPER` 	| Zookeper service address 
|`KAFKA_CLUSTERS_2_SCHEMAREGISTRY`   	|SchemaRegistry's address
|`KAFKA_CLUSTERS_2_SCHEMANAMETEMPLATE`  |How keys are saved to schemaRegistry
|`KAFKA_CLUSTERS_2_JMXPORT`        	|Open jmxPosrts of a broker