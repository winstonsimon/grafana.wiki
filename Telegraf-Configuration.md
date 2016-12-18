```json
[global_tags]
[agent]
  interval = "10s"
  round_interval = true
  metric_batch_size = 1000
  metric_buffer_limit = 10000
  collection_jitter = "0s"
  flush_interval = "10s"
  flush_jitter = "0s"
  precision = ""
  debug = false
  quiet = false
  hostname = ""
  omit_hostname = false
[[outputs.influxdb]]
  urls = ["http://xxxxx:8086"]
  database = "telegraf"
  retention_policy = ""
  write_consistency = "any"
  timeout = "5s"
[[inputs.cpu]]
  percpu = true
  totalcpu = true
  fielddrop = ["time_*"]
[[inputs.disk]]
  ignore_fs = ["tmpfs", "devtmpfs"]
[[inputs.diskio]]
[[inputs.kernel]]
[[inputs.mem]]
[[inputs.processes]]
[[inputs.swap]]
[[inputs.system]]
 [[inputs.net]]
 [[inputs.netstat]]
[[inputs.jolokia]]
    context = "/jolokia/read"
[[inputs.jolokia.servers]]
    port = "8778"
[[inputs.jolokia.metrics]]
    name = "heap"
    mbean  = "java.lang:type=Memory"
    attribute = "HeapMemoryUsage"
[[inputs.jolokia.metrics]]
    name = "non_heap"
    mbean  = "java.lang:type=Memory"
    attribute = "NonHeapMemoryUsage"
[[inputs.jolokia.metrics]]
    name = "pending_finalizer"
    mbean  = "java.lang:type=Memory"
    attribute = "ObjectPendingFinalizationCount"
[[inputs.jolokia.metrics]]
    name = "threads"
    mbean  = "java.lang:type=Threading"
    attribute = "ThreadCount"
[[inputs.jolokia.metrics]]
    name = "threads_daemon"
    mbean  = "java.lang:type=Threading"
    attribute = "DaemonThreadCount"
[[inputs.jolokia.metrics]]
    name = "class_count"
    mbean  = "java.lang:type=ClassLoading"
    attribute = "LoadedClassCount,UnloadedClassCount,TotalLoadedClassCount"
[[inputs.jolokia.metrics]]
    name = "garbage_collector"
    mbean  = "java.lang:type=GarbageCollector,*"
    attribute = "CollectionTime,CollectionCount"
[[inputs.jolokia.metrics]]
    name = "memory_pool"
    mbean  = "java.lang:type=MemoryPool,name=Code Cache"
    attribute = "Usage"
```