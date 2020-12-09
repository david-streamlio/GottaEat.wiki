Demonstrate DAP using the population of an feature vector as the use case. Data can come from different sources

Low-latency -- through high-latency spectrum

State Store for ML models
In-memory data grid for locations, etc. 
ScyllaDB for pre-computed features in the feature store
Traditional DBs for device IDs, customer address, etc.

## Shared feature store
We found great value in building a centralized Feature Store in which teams can create and manage canonical features to be used by their teams and shared with others. At a high level, it accomplishes two things:  

1. It allows users to easily add features they have built into a shared feature store, requiring only a small amount of extra metadata (owner, description, SLA, etc.) on top of what would be required for a feature generated for private, project-specific usage.

2. Once features are in the Feature Store, they are very easy to consume, both online and offline, by referencing a feature’s simple canonical name in the model configuration. Equipped with this information, the system handles joining in the correct HDFS data sets for model training or batch prediction and fetching the right value from Cassandra (low-latency data store) for near-real-time predictions.

3. Features in the Feature Store are automatically calculated and updated daily.

### Implementation
* Feature store per domain object; e.g customer, restaurants, drivers, etc.
* Implemented as "wide" tables in ScyllaDB with multiple features for each, e.g. restaurant [avg meal prep time last 7 days], [avg meal prep time last hour], etc. 