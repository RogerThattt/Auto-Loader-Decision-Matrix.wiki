Welcome to the Auto-Loader-Decision-Matrix wiki!

<html>
<body>
<!--StartFragment--><h3 data-start="154" data-end="203">✅ Enhanced Ingestion Strategy Decision Matrix</h3>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Criteria | Auto Loader | Batch Read | JDBC | Event Ingestion (Kafka/Kinesis) | Auto Loader: Yes/No | 💬 Comments
-- | -- | -- | -- | -- | -- | --
Source Type | Cloud storage (S3/ADLS/GCS) | Cloud/on-prem storage | RDBMS | Pub/Sub/event queues | ✅ Yes | Auto Loader is designed for file-based ingestion in cloud object stores
File Arrival Pattern | Streaming / frequent | One-time / bulk | N/A | Continuous low-latency events | ✅ Yes | Auto Loader is optimized for new-file detection and incremental loads
Latency Requirement | Low (secs–mins) | High (hours–daily) | Medium | Very low (ms–secs) | ✅ Yes | Auto Loader supports near real-time via structured streaming
Data Volume (daily) | Medium–High (100s GB+) | High | Low–Medium | Very High | ✅ Yes | Auto Loader scales well with high file counts; avoids directory listing
Schema Drift Handling | ✅ Yes (mergeSchema, evolution) | ❌ No | ❌ No | ❌ No (needs schema registry) | ✅ Yes | Auto Loader can infer and evolve schema dynamically
Checkpointing / Fault Tolerance | ✅ Built-in | ❌ Manual | ❌ Manual | ✅ With streaming | ✅ Yes | Checkpointing is handled by Spark structured streaming
File Format Support | JSON, CSV, Parquet, Avro | All Spark-supported | N/A | JSON, Avro, Protobuf | ✅ Yes | Auto Loader supports all common semi-structured formats
Cost Efficiency | ✅ Scales efficiently | ✅ OK for batch | ❌ May incur DB load | ⚠️ Infra-dependent | ✅ Yes | Event-driven file discovery reduces API/listing cost on large volumes
Ease of Setup | ✅ Simple | ✅ Simple | ⚠️ Medium (credentials, tuning) | ⚠️ Complex infra | ✅ Yes | Minimal setup with cloudFiles and structured streaming
Supports Schema Evolution | ✅ Yes | ❌ Manual | ❌ No | ❌ External schema control needed | ✅ Yes | Ideal for dynamic JSON-like structures
Works with On-Prem Storage | ❌ No | ✅ Yes | ❌ Not for files | ❌ Not applicable | ❌ No | Auto Loader is limited to cloud-native file sources
Supports Backfill of Historical Files | ⚠️ Limited | ✅ Yes | ✅ Yes | ❌ Not applicable | ❌ No | Batch read is better for bulk historical loading
Ideal for Manual or Infrequent Uploads | ❌ Overkill | ✅ Yes | ✅ Yes | ❌ No | ❌ No | Batch is simpler for rarely uploaded files (e.g. monthly XLS uploads)
Used in DLT Pipelines | ✅ Fully supported | ✅ Supported | ⚠️ JDBC ingestion step needed | ⚠️ Requires connector | ✅ Yes | Auto Loader integrates well into Bronze layer of Delta Live Tables

</div></div><!--EndFragment-->
</body>
</html>
