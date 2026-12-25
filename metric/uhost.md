# uhost云主机

| 产品中文名称 | 产品唯一标识 | 指标唯一标识                                 | 指标中文名称             | 单位  | 备注 |
|--------|--------|----------------------------------------|--------------------|-----|----|
| 云主机    | uhost  | uhost_cpu_used                         | CPU使用率             | %   |    |
| 云主机    | uhost  | uhost_disk_read                        | 磁盘读吞吐              | Bps |    |
| 云主机    | uhost  | uhost_disk_write                       | 磁盘写吞吐              | Bps |    |
| 云主机    | uhost  | uhost_disk_read_times                  | 磁盘读次数              | 次/s |    |
| 云主机    | uhost  | uhost_disk_write_times                 | 磁盘写次数              | 次/s |    |
| 云主机    | uhost  | uhost_net_in_flow                      | 网卡入带宽              | bps |    |
| 云主机    | uhost  | uhost_net_out_flow                     | 网卡出带宽              | bps |    |
| 云主机    | uhost  | uhost_net_in_packets                   | 网卡入包量              | 个/s |    |
| 云主机    | uhost  | uhost_net_out_packets                  | 网卡出包量              | 个/s |    |
| 云主机    | uhost  | cloudwatch_memory_usage                | 内存使用率              | %   |    |
| 云主机    | uhost  | cloudwatch_data_disk_used_per          | 数据盘使用率             | %   |    |
| 云主机    | uhost  | cloudwatch_sys_disk_used_per           | 系统盘使用率             | %   |    |
| 云主机    | uhost  | cloudwatch_runnable_process_count      | 运行进程数              | 个   |    |
| 云主机    | uhost  | cloudwatch_block_process_count         | 阻塞进程数              | 个   |    |
| 云主机    | uhost  | cloudwatch_disk_read_only              | 只读磁盘数量             | 个   |    |
| 云主机    | uhost  | cloudwatch_process_count               | 进程总数               | 个   |    |
| 云主机    | uhost  | cloudwatch_tcp_connection_count        | TCP连接数             | 个   |    |
| 云主机    | uhost  | cloudwatch_loadavg1m                   | LoadAverage 1min   | 无单位 |    |
| 云主机    | uhost  | cloudwatch_loadavg5m                   | LoadAverage 5min   | 无单位 |    |
| 云主机    | uhost  | cloudwatch_loadavg15m                  | LoadAverage 15min  | 无单位 |    |
| 云主机    | uhost  | cloudwatch_tcp_establish_count         | TCP_ESTABLISHED_状态数  | 个   |    |
| 云主机    | uhost  | cloudwatch_tcp_time_wait_count         | TCP_TIME_WAIT_状态数    | 个   |    |
| 云主机    | uhost  | cloudwatch_tcp_close_wait_count        | TCP_CLOSE_WAIT_状态数   | 个   |    |
| 云主机    | uhost  | cloudwatch_tcp_listen_count            | TCP_LISTEN_状态数       | 个   |    |
| 云主机    | uhost  | cloudwatch_tcp_syn_sent_count          | TCP_SYN_SENT_状态数     | 个   |    |
| 云主机    | uhost  | cloudwatch_tcp_syn_recv_count          | TCP_SYN_RECEIVED_状态数 | 个   |    |
| 云主机    | uhost  | cloudwatch_tcp_fin_wait1_count         | TCP_FIN_WAIT1_状态数    | 个   |    |
| 云主机    | uhost  | cloudwatch_tcp_fin_wait2_count         | TCP_FIN_WAIT2_状态数    | 个   |    |
| 云主机    | uhost  | cloudwatch_tcp_last_ack_count          | TCP_LAST_ACK_状态数     | 个   |    |
| 云主机    | uhost  | cloudwatch_tcp_closing_count           | TCP_CLOSING_状态数      | 个   |    |
| 云主机    | uhost  | cloudwatch_tcp_closed_count            | TCP_CLOSED_状态数       | 个   |    |
| 云主机    | uhost  | cloudwatch_memory_free_space           | 空闲内存量              | MB  |    |
| 云主机    | uhost  | cloudwatch_memory_actualused_space     | 已用内存量              | MB  |    |
| 云主机    | uhost  | cloudwatch_memory_available_space      | 可用内存量              | MB  |    |
| 云主机    | uhost  | cloudwatch_gpu_util                    | GPU卡使用率            | %   |    |
| 云主机    | uhost  | cloudwatch_gpu_uncorr_ecc              | GPU卡ecc纠错          | 次   |    |
| 云主机    | uhost  | cloudwatch_gpu_driver_detectable       | GPU卡驱动可识别性         | 无单位 |    |
| 云主机    | uhost  | cloudwatch_gpu_memory_used             | GPU卡显存使用量          | MB  |    |
| 云主机    | uhost  | cloudwatch_gpu_memory_usage            | GPU卡显存使用率          | %   |    |
| 云主机    | uhost  | cloudwatch_available_gpu_num_by_driver | 驱动识别的GPU卡数量        | 个   |    |
| 云主机    | uhost  | cloudwatch_available_gpu_num_by_pcie   | 硬件识别的GPU卡数量        | 个   |    |
| 云主机    | uhost  | cloudwatch_diskpart_inode_usage        | 文件系统inode使用率       | %   |    |
| 云主机    | uhost  | cloudwatch_gpu_power_usage             | GPU功耗使用率         | %   |    |
| 云主机    | uhost  | cloudwatch_gpu_memory_free             | GPU显存空闲量         | MB  |    |
| 云主机    | uhost  | cloudwatch_gpu_memory_total            | GPU显存总量           | MB  |    |
| 云主机    | uhost  | cloudwatch_gpu_utilization_encoder     | 编码器使用率          | %   |    |
| 云主机    | uhost  | cloudwatch_gpu_utilization_decoder     | 解码器使用率          | %   |    |
| 云主机    | uhost  | cloudwatch_pcie_link_gen_gpucurrent    | PCI-E当前链路版本     | 无单位 |    |
| 云主机    | uhost  | cloudwatch_pcie_link_gen_gpumax        | GPU和PCI-E的最大链路版本 | 无单位 |    |
| 云主机    | uhost  | cloudwatch_pcie_link_width_current     | PCI-E当前链路带宽     | 无单位 |    |
| 云主机    | uhost  | cloudwatch_pcie_link_width_max         | PCI-E最大链路带宽     | 无单位 |    |
| 云主机    | uhost  | cloudwatch_pcie_util_tx                | PCI-E发送量           | MB/s |    |
| 云主机    | uhost  | cloudwatch_pcie_util_rx                | PCI-E接受量           | MB/s |    |
| 云主机    | uhost  | cloudwatch_gpu_power_draw              | GPU功耗使用量         | 瓦  |    |
| 云主机    | uhost  | cloudwatch_gpu_power_limit             | GPU功耗总量           | 瓦  |    |
| 云主机    | uhost  | cloudwatch_nvlink_link_state           | NVLink链路激活状态    | 无单位 |    |
| 云主机    | uhost  | cloudwatch_nvlink_throughput_raw_tx    | NVLink当前发送（TX）速率 | MB/s |    |
| 云主机    | uhost  | cloudwatch_nvlink_throughput_raw_rx    | NVLink当前接收（RX）速率 | MB/s |    |
| 云主机    | uhost  | cloudwatch_gpu_card_down               | GPU掉卡               | 无单位 |    |
| 云主机    | uhost  | cloudwatch_cpu_usage                   | Agent_CPU使用率       | %   |    |
| 云主机    | uhost  | cloudwatch_cpu_usage_idle              | Agent_CPU空闲时间占比 | %   |    |
| 云主机    | uhost  | cloudwatch_cpu_usage_usr               | Agent_用户空间CPU占比 | %   |    |
| 云主机    | uhost  | cloudwatch_cpu_usage_sys               | Agent_内核空间CPU占比 | %   |    |
| 云主机    | uhost  | cloudwatch_cpu_usage_iowait            | Agent_CPUIO等待状态占比 | %   |    |
| 云主机    | uhost  | cloudwatch_cpu_usage_irq               | Agent_CPU中断时间占比 | %   |    |
| 云主机    | uhost  | cloudwatch_cpu_usage_softirq           | Agent_CPU软中断时间占比 | %   |    |
| 云主机    | uhost  | cloudwatch_memory_system_usage         | Agent_系统内存使用率  | %   |    |
| 云主机    | uhost  | cloudwatch_process_cpu_usage           | Agent_CPU使用率（进程维度） | %   | 需开启进程监控。 |
| 云主机    | uhost  | cloudwatch_process_mem_usage           | Agent_内存使用率（进程维度） | %   | 需开启进程监控。 |
| 云主机    | uhost  | cloudwatch_process_open_files          | Agent_打开文件数（进程维度） | 个  | 需开启进程监控。 |
| 云主机    | uhost  | cloudwatch_process_match_count         | Agent_匹配进程数      | 个  | 需开启进程监控。 |
