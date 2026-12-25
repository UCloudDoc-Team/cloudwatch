# umem分布式版Redis

| 产品中文名称    | 产品唯一标识 | 指标唯一标识                       | 指标中文名称    | 单位  | 备注 |
|-----------|--------|------------------------------|-----------|-----|----|
| 分布式版Redis | umem   | umem_instance_usage          | 内存使用量     | KB  |    |
| 分布式版Redis | umem   | umem_instance_record         | key数量     | 个   |    |
| 分布式版Redis | umem   | umem_instance_get_qps        | 实例getQPS  | 次/s |    |
| 分布式版Redis | umem   | umem_instance_set_qps        | 实例SetQPS  | 次/s |    |
| 分布式版Redis | umem   | umem_instance_total_qps      | QPS       | 次/s |    |
| 分布式版Redis | umem   | umem_instance_get_hit_qps    | 命中次数      | 次/s |    |
| 分布式版Redis | umem   | umem_instance_get_hit_rate   | 命中率       | %   |    |
| 分布式版Redis | umem   | umem_instance_usage_ratio    | 内存使用率     | %   |    |
| 分布式版Redis | umem   | umem_block_max_usage_ratio   | 最大块内存使用率  | %   |    |
| 分布式版Redis | umem   | umem_redis_avg_load          | Redis平均负载 | %   |    |
| 分布式版Redis | umem   | umem_redis_siglenode_maxload | Redis最高负载 | %   |    |
| 分布式版Redis | umem   | umem_instance_conn_count     | 连接数量      | 个   |    |
| 分布式版Redis | umem   | umem_timeout_error           | 请求超时次数    | 次   |    |
| 分布式版Redis | umem   | umem_proxy_max_load          | 代理最高负载    | %   |    |
| 分布式版Redis | umem   | umem_proxy_avg_load          | 代理平均负载    | %   |    |
| 分布式版Redis | umem   | umem_output_bytes            | 出带宽       | Bps |    |
| 分布式版Redis | umem   | umem_input_bytes             | 入带宽       | Bps |    |
| 分布式版Redis | umem   | umem_fragmentation_ratio     | 碎片率       | %   |    |
| 分布式版Redis | umem   | umem_used_memory_dataset     | 数据内存使用量   | KB  |    |
| 分布式版Redis | umem   | umem_blocked_clients         | 阻塞连接数     | 个   |    |
| 分布式版Redis | umem   | umem_miss_per_sec            | 每秒miss率   | 次   |    |
| 分布式版Redis | umem   | umem_proxy_max_latency       | 最大延迟      | us  |    |
| 分布式版Redis | umem   | umem_proxy_avg_latency       | 平均延迟      | us  |    |
| 分布式版Redis | umem   | umem_proxy_p99_latency       | P99延迟     | us  |    |
| 分布式版Redis | umem   | umem_bandwidth_used_ratio    | 带宽使用率     | %   |    |
| 分布式版Redis | umem   | umem_failover_status         | 分布式Redis容灾切换状态 | bool |    |
