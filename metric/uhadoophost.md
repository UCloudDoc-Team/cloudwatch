# uhadoophost托管Hadoop集群节点

| 产品中文名称       | 产品唯一标识      | 指标唯一标识                                               | 指标中文名称                           | 单位  | 备注 |
|--------------|-------------|------------------------------------------------------|----------------------------------|-----|----|
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_sys_disk_io_util                         | 系统盘磁盘io使用率                       | %   |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_data_disk_io_util                        | 数据盘磁盘io使用率                       | %   |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoop_live_node_count                              | 探活节点个数                           | 个   |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_agent_health                             | Agent在线状态                        | 无单位 |    |
| 托管Hadoop集群节点 | uhadoophost | uhost_cpu_used                                       | CPU使用率                           | %   |    |
| 托管Hadoop集群节点 | uhadoophost | uhost_disk_read                                      | 磁盘读吞吐                            | Bps |    |
| 托管Hadoop集群节点 | uhadoophost | uhost_disk_write                                     | 磁盘写吞吐                            | Bps |    |
| 托管Hadoop集群节点 | uhadoophost | uhost_disk_read_times                                | 磁盘读次数                            | 次/s |    |
| 托管Hadoop集群节点 | uhadoophost | uhost_disk_write_times                               | 磁盘写次数                            | 次/s |    |
| 托管Hadoop集群节点 | uhadoophost | uhost_net_in_flow                                    | 网卡入带宽                            | bps |    |
| 托管Hadoop集群节点 | uhadoophost | uhost_net_out_flow                                   | 网卡出带宽                            | bps |    |
| 托管Hadoop集群节点 | uhadoophost | uhost_net_in_packets                                 | 网卡入包量                            | 个/s |    |
| 托管Hadoop集群节点 | uhadoophost | uhost_net_out_packets                                | 网卡出包量                            | 个/s |    |
| 托管Hadoop集群节点 | uhadoophost | cloudwatch_memory_usage                              | 内存使用率                            | %   |    |
| 托管Hadoop集群节点 | uhadoophost | cloudwatch_data_disk_used_per                        | 数据盘使用率                           | %   |    |
| 托管Hadoop集群节点 | uhadoophost | cloudwatch_sys_disk_used_per                         | 系统盘使用率                           | %   |    |
| 托管Hadoop集群节点 | uhadoophost | cloudwatch_runnable_process_count                    | 运行进程数                            | 个   |    |
| 托管Hadoop集群节点 | uhadoophost | cloudwatch_block_process_count                       | 阻塞进程数                            | 个   |    |
| 托管Hadoop集群节点 | uhadoophost | cloudwatch_disk_read_only                            | 只读磁盘数量                           | 个   |    |
| 托管Hadoop集群节点 | uhadoophost | cloudwatch_process_count                             | 进程总数                             | 个   |    |
| 托管Hadoop集群节点 | uhadoophost | cloudwatch_tcp_connection_count                      | TCP连接数                           | 个   |    |
| 托管Hadoop集群节点 | uhadoophost | cloudwatch_loadavg1m                                 | LoadAverage 1min                 | 无单位 |    |
| 托管Hadoop集群节点 | uhadoophost | cloudwatch_loadavg5m                                 | LoadAverage 5min                 | 无单位 |    |
| 托管Hadoop集群节点 | uhadoophost | cloudwatch_loadavg15m                                | LoadAverage 15min                | 无单位 |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_heap_memoryusage                   | HBase节点堆内存使用率                    | %   |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_delete_time_mean                   | Delete平均延迟                       | ms  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_mutate_num_ops                     | Mutate请求量                        | 个/s |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_delete_num_ops                     | Delete请求量                        | 个/s |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_increment_num_ops                  | Increment请求量                     | 个/s |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_get_num_ops                        | Get请求量                           | 个/s |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_put_num_ops                        | Put请求量                           | 个/s |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_get_time_mean                      | Get平均延迟                          | ms  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_scan_time_mean                     | Scan平均延迟                         | ms  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_put_time_mean                      | Put平均延迟                          | ms  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_increment_time_mean                | Increment平均延迟                    | ms  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_append_time_mean                   | Append平均延迟                       | ms  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_num_calls_in_priority_q            | 优先队列 RPC 请求数                     | 个   |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_num_calls_in_replicatio            | 复制队列 RPC请求数                      | 个   |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_num_calls_in_general_qu            | 通用队列 RPC 请求数                     | 个   |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_num_calls_in_write_queu            | 写调用队列 RPC 请求数                    | 个   |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_num_calls_in_read_queue            | 读调用队列 RPC 请求数                    | 个   |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_num_calls_in_scan_queue            | 扫描调用队列 RPC 请求数                   | 个   |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_hlog_file_count                    | HLog文件数                          | 个   |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_store_count                        | Store 个数                         | 个   |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_block_cache_express_hit            | 读缓存命中率                           | %   |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_append_num_ops                     | Append 请求量                       | 个/s |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_master_num_open_connect            | HMaster RPC连接数                   | 个   |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_master_start_time                  | HMaster启动时间                      | s   |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_master_actived                     | HMaster状态是否为Active               | 无单位 |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_region_count                       | Region数量                         | 个   |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_failed_sanity_check_exc            | FailedSanityCheckException次数     | 次   |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_not_serving_region_exce            | NotServingRegionException次数      | 次   |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_out_of_order_scanner_ne            | OutOfOrderScannerNextException次数 | 次   |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_region_moved_exception             | RegionMovedException次数           | 次   |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_region_too_busy_excepti            | RegionTooBusyException次数         | 次   |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_unknown_scanner_excepti            | UnknownScannerException次数        | 次   |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_request_total_rate                 | 请求量                              | 个/s |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_read_request_rate                  | 读取量                              | 个/s |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_write_request_rate                 | 写入量                              | 个/s |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_region_server_get_time_p99_time    | 99%Get请求时延                       | ms  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_scan_p99_time                      | 99%Scan请求时延                      | ms  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_region_server_put_time_p99_time    | 99%Put请求时延                       | ms  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_increment_p99_time                 | 99%Increment请求时延                 | ms  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_region_server_append_time_p99_time | 99%Append请求时延                    | ms  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_hbase_region_server_delete_time_p99_time | 99%Delete请求时延                    | ms  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_fe_status                                | FE节点状态                               | 无单位 |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_fe_jvm_thread_count                      | FE当前线程数                             | 个  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_fe_jvm_thread_peak_count                 | 峰值线程数                               | 个  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_fe_jvm_non_heap_size_bytes_used          | FE非堆内存已使用字节数                   | Byte |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_fe_jvm_non_heap_size_bytes_committed     | FE非堆内存已提交字节数                   | Byte |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_fe_jvm_heap_size_bytes_max               | FE堆内存最大字节数                       | Byte |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_fe_jvm_heap_size_bytes_committed         | FE堆内存已提交字节数                     | Byte |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_fe_jvm_heap_size_bytes_used              | FE堆内存已使用字节数                     | Byte |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_load_add                    | FE新增加载任务数                         | 次  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_routine_load_paused         | FE暂停的例行加载任务数                   | 次  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_load_finished               | FE完成的加载任务数                       | 次  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_edit_log_write              | FEEdit日志写入次数                       | 次  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_edit_log_read               | FEEdit日志读取次数                       | 次  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_edit_log_size_bytes         | FEEdit日志大小                           | Byte |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_query_latency_ms_count      | FE查询延迟统计次数                       | 个/min |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_query_latency_ms_sum        | FE查询延迟总和                           | 毫秒 |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_query_latency_ms_p99        | FE99%分位查询延迟                        | 毫秒 |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_query_latency_ms_p95        | FE95%分位查询延迟                        | 毫秒 |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_query_latency_ms_p999       | FE99.9%分位查询延迟                      | 毫秒 |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_query_latency_ms_p90        | FE90%分位查询延迟                        | 毫秒 |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_qps                         | FE每秒查询数                             | 个/s |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_image_write                 | FE镜像写入次数                           | 次  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_query_timeout_rate          | FE查询超时率                             | %   |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_query_success               | FE成功查询数                             | 个/min |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_slow_query                  | FE慢查询数                               | 个/min |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_query_err                   | FE查询错误数                             | 个/min |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_connection_total            | FE总连接数                               | 个  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_status                      | BE节点状态                               | 无单位 |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_update_rowset_commit_request_failed | BERowset提交请求失败次数                 | 个/min |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_writable_blocks_total       | BE可写块总数                             | 个  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_network_send_packets_eth0   | BE网络发送数据包数                       | 个/min |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_network_receive_packets     | BE网络接收数据包数                       | 个/min |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_network_send_bytes          | BE网络发送字节数                         | Byte |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_network_receive_bytes       | BE网络接收字节数                         | Byte |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_jemalloc_allocated_bytes    | BEJemalloc分配的内存量                   | Byte |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_load_rows                   | BE加载行数                               | 无单位 |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_load_bytes                  | BE加载字节数                             | Byte |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_fd_num_used                 | BE已使用的文件描述符数                   | 个  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_process_fd_num_used         | BE进程使用的文件描述符数                 | 个  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_disks_avail_capacity        | BE磁盘可用容量                           | Byte |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_disks_data_used_capacity    | BE节点已使用磁盘容量                     | Byte |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_disk_bytes_written          | BE节点磁盘写入字节数                     | Byte |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_disk_bytes_read             | BE节点磁盘读取字节数                     | Byte |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_max_disk_io_util_percent    | BE最大磁盘IO利用率                       | %   |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_bytes_read_total            | BE总读取字节数                           | Byte |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_bytes_written_total         | BE总写字节数                             | Byte |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_engine_requests_cumulative_compaction_total | BE累积compaction总请求数                 | 个  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_engine_requests_clone_total | BE克隆总请求数                           | 个  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_engine_requests_schema_change_total | BESchema变更总请求数                     | 个  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_tablet_update_max_compaction_score | BEUpdateCompaction最高分数               | 无单位 |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_tablet_cumulative_max_compaction_score | BECumulativeCompaction最高分数           | 无单位 |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_tablet_base_max_compaction_score | BEBaseCompaction最高分数                 | 无单位 |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_fe_leader_status                         | FE节点leader状态                         | 无单位 |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_be_service_start_time_seconds  | StarRocksBE服务启动时间                  | 秒  |    |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_query_err_rate              | FE 查询错误率                            | %   | 适用于 StarRocks FE 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_query_latency_avg           | FE 查询平均延迟                          | 毫秒 | 适用于 StarRocks FE 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_jvm_young_gc_count          | FE Young GC 次数                         | 次/s | 适用于 StarRocks FE 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_query_total                 | FE 查询总数                              | 个/s | 适用于 StarRocks FE 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_jvm_young_gc_time           | FE Young GC 耗时                         | 毫秒 | 适用于 StarRocks FE 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_jvm_old_used_bytes          | FE 老年代已使用                          | Byte | 适用于 StarRocks FE 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_jvm_old_gc_time             | FE Old GC 耗时                           | 毫秒 | 适用于 StarRocks FE 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_jvm_old_gc_count            | FE Old GC 次数                           | 次/s | 适用于 StarRocks FE 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_jvm_old_used_ratio          | FE 老年代使用率                          | %   | 适用于 StarRocks FE 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_heap_used_ratio             | FE 堆内存使用率                          | %   | 适用于 StarRocks FE 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_txn_begin                   | FE 事务开始数                            | 个/s | 适用于 StarRocks FE 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_insert_load_duration        | FE Insert Load 耗时                      | 毫秒 | 适用于 StarRocks FE 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_insert_load_success         | FE Insert Load 成功数                    | 个/s | 适用于 StarRocks FE 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_insert_load_failed          | FE Insert Load 失败数                    | 个/s | 适用于 StarRocks FE 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_txn_success                 | FE 事务成功数                            | 个/s | 适用于 StarRocks FE 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_txn_failed                  | FE 事务失败数                            | 个/s | 适用于 StarRocks FE 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_fe_txn_reject                  | FE 事务拒绝数                            | 个/s | 适用于 StarRocks FE 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_load_rows                   | CN 导入数据行数                          | 行/s | 适用于 StarRocks CN 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_scan_bytes                  | CN 扫描数据量                            | Bytes/s | 适用于 StarRocks CN 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_load_bytes                  | CN 导入数据量                            | Bytes/s | 适用于 StarRocks CN 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_stream_load_avg_duration    | CN Stream Load 平均耗时                  | 毫秒 | 适用于 StarRocks CN 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_stream_load_bytes           | CN Stream Load 导入数据量                | Bytes/s | 适用于 StarRocks CN 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_stream_load_duration        | CN Stream Load 累计耗时                  | 毫秒 | 适用于 StarRocks CN 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_stream_load_requests        | CN Stream Load 请求数                    | 个/s | 适用于 StarRocks CN 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_scan_rows                   | CN 扫描数据行数                          | 行/s | 适用于 StarRocks CN 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_writable_blocks_total       | CN 可写块总数                            | 个  | 适用于 StarRocks CN 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_fd_num_used                 | CN 已使用文件描述符数                    | 个  | 适用于 StarRocks CN 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_update_rowset_commit_request_failed | CN Rowset 提交请求失败数                 | 个/s | 适用于 StarRocks CN 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_jemalloc_allocated_bytes    | CN Jemalloc 分配内存                     | Byte | 适用于 StarRocks CN 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_stream_load_rows            | CN Stream Load 导入行数                  | 行/s | 适用于 StarRocks CN 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_disks_avail_capacity        | CN 磁盘可用容量                          | Byte | 适用于 StarRocks CN 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_max_disk_io_util_percent    | CN 最大磁盘 IO 利用率                    | %   | 适用于 StarRocks CN 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_disk_bytes_written          | CN 磁盘写入字节数                        | Bytes/s | 适用于 StarRocks CN 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_process_fd_num_used         | CN 进程使用文件描述符数                  | 个  | 适用于 StarRocks CN 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_disks_data_used_capacity    | CN 磁盘已用数据容量                      | Byte | 适用于 StarRocks CN 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_bytes_written_total         | CN 总写入字节数                          | Bytes/s | 适用于 StarRocks CN 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_engine_requests_schema_change_total | CN Schema Change 请求数                  | 个/s | 适用于 StarRocks CN 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_bytes_read_total            | CN 总读取字节数                          | Bytes/s | 适用于 StarRocks CN 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_engine_requests_clone_total | CN Clone 请求数                          | 个/s | 适用于 StarRocks CN 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_engine_requests_cumulative_compaction_total | CN Cumulative Compaction 请求数          | 个/s | 适用于 StarRocks CN 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_tablet_cumulative_max_compaction_score | CN Cumulative Compaction 最高分          | 个  | 适用于 StarRocks CN 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_tablet_base_max_compaction_score | CN Base Compaction 最高分                | 个  | 适用于 StarRocks CN 节点。 |
| 托管Hadoop集群节点 | uhadoophost | uhadoophost_starrocks_cn_tablet_update_max_compaction_score | CN Update Compaction 最高分              | 个  | 适用于 StarRocks CN 节点。 |
