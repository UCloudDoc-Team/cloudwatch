# uphost 裸金属云主机

| 产品中文名称 | 产品唯一标识 | 指标唯一标识                                        | 指标中文名称            | 单位  | 备注 |
|--------|--------|-----------------------------------------------|-------------------|-----|----|
| 裸金属云主机 | uphost | cloudwatch_uphost_root_space_usage            | 系统盘使用率            | %   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_data_space_usage            | 数据盘使用率            | %   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_load_avg1m                  | LoadAverage 1min  | 无单位 |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_load_avg5m                  | LoadAverage 5min  | 无单位 |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_load_avg15m                 | LoadAverage 15min | 无单位 |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_mem_usage                   | 内存使用率             | %   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_mem_free                    | 空闲内存量            | KB  |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_tcp_connect_count           | TCP连接数            | 个   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_process_count               | 进程总数              | 个   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_readonly_disk_count         | 只读磁盘数量            | 个   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_runnable_process_count      | 运行进程数             | 个   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_block_process_count         | 阻塞进程数             | 个   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_cpu_utilization             | Agent_CPU使用率      | %   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_nic_in                      | 网卡入带宽             | bps |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_nic_out                     | 网卡出带宽             | bps |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_net_packet_in               | 网卡入包量             | 个/s |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_net_packet_out              | 网卡出包量             | 个/s |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_gpu_temp                    | GPU温度             | ℃   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_disk_read_throughput        | 磁盘读吞吐             | Bps |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_disk_write_throughput       | 磁盘写吞吐             | Bps |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_disk_read_times             | 磁盘读次数             | 次/s |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_disk_write_times            | 磁盘写次数             | 次/s |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_gpu_util                    | GPU卡使用率           | %   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_gpu_uncorr_ecc              | GPU卡ecc纠错         | 次   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_gpu_driver_detectable       | GPU卡驱动可识别性        | 无单位 |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_gpu_memory_used             | GPU卡显存使用量         | MB  |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_gpu_memory_usage            | GPU卡显存使用率         | %   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_available_gpu_num_by_driver | 驱动识别的GPU卡数量       | 个   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_available_gpu_num_by_pcie   | 可识别pcle数量         | 个   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_gpu_power_draw              | GPU功耗使用量           | 瓦  |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_gpu_power_limit             | GPU功耗总量             | 瓦  |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_gpu_power_usage             | GPU功耗使用率           | %   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_gpu_memory_free             | GPU显存空闲量           | MB  |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_gpu_memory_total            | GPU显存总量             | MB  |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_gpu_utilization_encoder     | 编码器使用率            | %   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_gpu_utilization_decoder     | 解码器使用率            | %   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_pcie_link_gen_gpucurrent    | PCI-E当前链路版本       | 无单位 |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_pcie_link_gen_gpumax        | GPU和PCI-E的最大链路版本 | 无单位 |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_pcie_link_width_current     | PCI-E当前链路带宽       | 无单位 |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_pcie_link_width_max         | PCI-E最大链路带宽       | 无单位 |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_pcie_util_tx                | PCI-E发送量             | MB/s |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_pcie_util_rx                | PCI-E接受量             | MB/s |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_nvlink_link_state           | NVLink链路激活状态      | 无单位 |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_nvlink_throughput_raw_tx    | 当前发送（TX）速率      | MB/s |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_nvlink_throughput_raw_rx    | 当前接收（RX）速率      | MB/s |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_gpu_card_down               | GPU掉卡                 | 无单位 |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_tcp_listen_count            | TCP_LISTEN_状态数       | 个  |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_tcp_establish_count         | TCP_ESTABLISHED_状态数  | 个  |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_tcp_syn_sent_count          | TCP_SYN_SENT_状态数     | 个  |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_tcp_syn_recv_count          | TCP_SYN_RECEIVED_状态数 | 个  |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_tcp_last_ack_count          | TCP_LAST_ACK_状态数     | 个  |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_tcp_fin_wait2_count         | TCP_FIN_WAIT2_状态数    | 个  |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_tcp_fin_wait1_count         | TCP_FIN_WAIT1_状态数    | 个  |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_tcp_closed_count            | TCP_CLOSED_状态数       | 个  |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_tcp_close_wait_count        | TCP_CLOSE_WAIT_状态数   | 个  |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_tcp_time_wait_count         | TCP_TIME_WAIT_状态数    | 个  |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_tcp_closing_count           | TCP_CLOSING_状态数      | 个  |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_mem_available_space         | 可用内存量              | MB  |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_mem_actualused_space        | 已用内存量              | MB  |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_memory_ecc_errors           | 内存ECC错误数           | 个  |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_memory_noinfo_ecc_errors    | 无法定位的内存ECC错误   | 个  |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_cpu_usage_idle              | Agent_CPU空闲时间占比   | %   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_cpu_usage_usr               | Agent_用户空间CPU占比   | %   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_cpu_usage_sys               | Agent_内核空间CPU占比   | %   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_cpu_usage_iowait            | Agent_CPUIO等待状态占比 | %   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_cpu_usage_irq               | Agent_CPU中断时间占比   | %   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_cpu_usage_softirq           | Agent_CPU软中断时间占比 | %   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_cpu_usage_steal             | Agent_CPU抢占时间占比   | %   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_memory_system_usage         | Agent_系统内存使用率    | %   |    |
| 裸金属云主机 | uphost | cloudwatch_uphost_process_cpu_usage           | Agent_CPU使用率（进程维度） | %   | 需开启进程监控。 |
| 裸金属云主机 | uphost | cloudwatch_uphost_process_mem_usage           | Agent_内存使用率（进程维度） | %   | 需开启进程监控。 |
| 裸金属云主机 | uphost | cloudwatch_uphost_process_open_files          | Agent_打开文件数（进程维度） | 个  | 需开启进程监控。 |
| 裸金属云主机 | uphost | cloudwatch_uphost_process_match_count         | Agent_匹配进程数        | 个  | 需开启进程监控。 |
