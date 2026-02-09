# OAI 5G gNB 数据传输延时分析报告

## 目录
1. [概述](#1-概述)

2. [数据传输路径总览](#2-数据传输路径总览)

3. [下行数据传输路径](#3-下行数据传输路径)

4. [上行数据传输路径](#4-上行数据传输路径)

5. [MAC层调度器](#5-mac层调度器)

6. [PHY层处理](#6-phy层处理)

7. [线程模型与时序](#7-线程模型与时序)

   

---

## 1. 概述

本文档分析OpenAirInterface (OAI) 5G gNB实现中数据传输延时的关键函数和影响因素。OAI采用分层架构，数据传输涉及GTP-U、SDAP、PDCP、RLC、MAC、PHY等多个协议层，每层都可能引入不同程度的处理延时。

### 1.1 协议栈架构

```
┌─────────────────────────────────────────────────────────────┐
│                    核心网 (5GC)                              │
└─────────────────────────┬───────────────────────────────────┘
                          │ N3接口 (GTP-U)
┌─────────────────────────┴───────────────────────────────────┐
│                       GTP-U层                                │
├─────────────────────────────────────────────────────────────┤
│                       SDAP层                                 │
├─────────────────────────────────────────────────────────────┤
│                       PDCP层                                 │
├─────────────────────────────────────────────────────────────┤
│                       RLC层                                  │
├─────────────────────────────────────────────────────────────┤
│                       MAC层                                  │
├─────────────────────────────────────────────────────────────┤
│                       PHY层                                  │
└─────────────────────────┬───────────────────────────────────┘
                          │ 射频接口
┌─────────────────────────┴───────────────────────────────────┐
│                       RU (射频单元)                          │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 数据传输路径总览

### 2.1 下行数据流 (DL)
```
GTP-U → SDAP → PDCP → RLC → MAC → PHY → RF
```

### 2.2 上行数据流 (UL)
```
RF → PHY → MAC → RLC → PDCP → SDAP → GTP-U
```

---

## 3. 下行数据传输路径

### 3.1 GTP-U层

**文件位置**: `openair3/ocp-gtpu/gtp_itf.cpp`

| 函数名 | 行号 | 功能描述 |
|--------|------|----------|
| `gtpv1uReceiver()` | 1314 | GTP-U接收线程主函数 |
| `gtpv1uReceiveHandleMessage()` | 1257 | 处理接收到的GTP消息 |
| `Gtpv1uHandleGpdu()` | 1107 | 处理GTP-U用户数据PDU (DL数据入口) |

**调用链**:
```c
gtpv1uReceiver()
  → recvfrom()                    // UDP socket接收
  → gtpv1uReceiveHandleMessage()
    → Gtpv1uHandleGpdu()
      → uedata.callBackSDAP()     // 调用SDAP回调
```

**延时来源**:
- `pthread_mutex_lock(&globGtp.gtp_lock)` - TEID映射表保护锁
- `recvfrom()` - UDP socket阻塞等待

### 3.2 SDAP层

**文件位置**: `openair2/SDAP/nr_sdap/nr_sdap_entity.c`

| 函数名 | 功能描述 |
|--------|----------|
| `nr_sdap_tx_entity()` | SDAP发送实体，添加SDAP头部 |
| `sdap_data_req()` | SDAP数据请求入口 |

**调用链**:
```c
nr_sdap_tx_entity()
  → entity->qfi2drb_map()         // QFI到DRB映射
  → memcpy()                       // 添加SDAP头部
  → nr_pdcp_data_req_drb()        // 调用PDCP层
```

**延时来源**:
- `memcpy()` - SDAP头部拼接 (影响较小)

### 3.3 PDCP层

**文件位置**: `openair2/LAYER2/nr_pdcp/nr_pdcp_oai_api.c`

| 函数名 | 行号 | 功能描述 |
|--------|------|----------|
| `nr_pdcp_data_req_drb()` | - | PDCP数据请求入口 |
| `deliver_pdu_drb_gnb()` | 462 | gNB侧DRB PDU传递 |
| `enqueue_rlc_data_req()` | 186 | 将数据放入RLC请求队列 |
| `rlc_data_req_thread()` | 144 | RLC数据请求处理线程 |

**调用链**:
```c
nr_pdcp_data_req_drb()
  → entity->send_pdu()            // PDCP实体处理(加密、SN)
  → deliver_pdu_drb_gnb()
    → malloc16() + memcpy()       // 内存分配和拷贝
    → enqueue_rlc_data_req()      // 放入RLC队列
```

**延时来源**:
- `pthread_mutex_lock(&q.m)` - RLC队列互斥锁
- `pthread_cond_wait(&q.c, &q.m)` - 队列满时等待
- `malloc16()` + `memcpy()` - 内存操作
- `rlc_data_req_queue` 队列大小为10000

### 3.4 RLC层

**文件位置**: `openair2/LAYER2/nr_rlc/nr_rlc_oai_api.c`

| 函数名 | 行号 | 功能描述 |
|--------|------|----------|
| `nr_rlc_data_req()` | 260 | RLC数据请求入口 |
| `nr_mac_rlc_data_req()` | 193 | MAC从RLC获取数据 |
| `rb->generate_pdu()` | 211 | 生成RLC PDU |

**调用链**:
```c
// 数据入队
nr_rlc_data_req()
  → nr_rlc_manager_lock()
  → rb->recv_sdu()                // RLC实体接收SDU
  → nr_rlc_manager_unlock()

// MAC调度时拉取
nr_mac_rlc_data_req()
  → nr_rlc_manager_lock()
  → rb->generate_pdu()            // 生成PDU供MAC发送
  → nr_rlc_manager_unlock()
```

**延时来源**:
- `nr_rlc_manager_lock()` - RLC UE管理器锁
- RLC内部TX/RX缓冲队列

### 3.5 MAC层

**文件位置**: `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler_dlsch.c`

| 函数名 | 功能描述 |
|--------|----------|
| `gNB_dlsch_ulsch_scheduler()` | 主调度器入口 |
| `nr_schedule_ue_spec()` | UE专用PDSCH调度 |
| `pf_dl()` | 比例公平下行调度算法 |
| `post_process_dlsch()` | DLSCH后处理，从RLC获取数据 |

**调用链**:
```c
gNB_dlsch_ulsch_scheduler()
  → NR_SCHED_LOCK(&gNB->sched_lock)
  → nr_schedule_ue_spec()
    → pf_dl()                      // 比例公平调度
    → post_process_dlsch()
      → nr_mac_rlc_data_req()      // 从RLC获取数据
      → memcpy()                   // TX_req填充
  → NR_SCHED_UNLOCK(&gNB->sched_lock)
```

**延时来源**:
- `NR_SCHED_LOCK(&gNB->sched_lock)` - 调度器全局锁
- `memcpy()` - TX_req填充
- 调度算法计算时间

### 3.6 PHY层

**文件位置**:
- `executables/nr-gnb.c`
- `openair1/SCHED_NR/phy_procedures_nr_gNB.c`
- `openair1/PHY/NR_TRANSPORT/nr_dlsch_coding.c`

| 函数名 | 功能描述 |
|--------|----------|
| `tx_func()` | L1发送线程主函数 |
| `phy_procedures_gNB_TX()` | PHY发送处理入口 |
| `nr_generate_pdsch()` | PDSCH生成 |
| `nr_dlsch_encoding()` | DLSCH编码(LDPC) |
| `ru_tx_func()` | RU发送函数 |

**调用链**:
```c
L1_tx_thread()
  → pullNotifiedFIFO(&gNB->L1_tx_out)   // 等待TX任务
  → tx_func()
    → ifi->NR_slot_indication()          // 触发MAC调度
    → phy_procedures_gNB_TX()
      → nr_generate_pdsch()
        → nr_dlsch_encoding()            // LDPC编码
          → nr_segmentation()            // 码块分段
          → nrLDPC_coding_encoder()      // LDPC编码器
        → nr_dlsch_layer_mapping()       // 层映射
        → nr_dlsch_resource_mapping()    // 资源映射
    → ru_tx_func()                       // RF发送
```

**延时来源**:
- `pullNotifiedFIFO()` / `pushNotifiedFIFO()` - 线程间通信
- `nrLDPC_coding_encoder()` - LDPC编码 (计算密集)
- 线程池并行处理开销

---

## 4. 上行数据传输路径

### 4.1 RF接收和PHY前端

**文件位置**: `executables/nr-ru.c`, `executables/nr-gnb.c`

| 函数名 | 功能描述 |
|--------|----------|
| `ru_thread` | RU主线程 |
| `rx_rf` | 从射频前端读取IQ采样 |
| `L1_rx_thread` | L1接收处理线程 |
| `rx_func` | 核心RX处理入口 |

**调用链**:
```c
ru_thread()
  → ru->fh_south_in()                    // rx_rf接收
  → ru->feprx()                          // 前端DFT处理
  → pushNotifiedFIFO(&gNB->L1_tx_out)    // 推送TX任务

L1_rx_thread()
  → pullNotifiedFIFO(&gNB->resp_L1)
  → rx_func()
    → L1_nr_prach_procedures()           // PRACH检测
    → phy_procedures_gNB_uespec_RX()     // UE特定RX处理
    → gNB->if_inst->NR_UL_indication()   // 上报MAC层
```

### 4.2 PHY层解调解码

**文件位置**: `openair1/SCHED_NR/phy_procedures_nr_gNB.c`

| 函数名 | 行号 | 功能描述 |
|--------|------|----------|
| `phy_procedures_gNB_uespec_RX` | 862 | UE特定接收处理主函数 |
| `nr_pusch_channel_estimation` | - | PUSCH信道估计 |
| `nr_rx_pusch` | - | PUSCH接收器(均衡、解调) |
| `nr_ulsch_procedures` | 363 | ULSCH处理协调函数 |
| `nr_ulsch_decoding` | 112 | LDPC解码主函数 |

**调用链**:
```c
phy_procedures_gNB_uespec_RX()
  → nr_pusch_channel_estimation()        // 信道估计
  → nr_rx_pusch()                        // PUSCH接收
  → nr_ulsch_procedures()
    → nr_ulsch_decoding()
      → nr_deinterleaving_ldpc()         // 解交织
      → nr_rate_matching_ldpc_rx()       // 速率解匹配
      → nrLDPC_coding_decoder()          // LDPC解码
```

**延时来源**:
- **LDPC迭代解码** - 主要延时贡献者，最大迭代次数由`max_ldpc_iterations`控制
- 信道估计计算
- 线程池并行解码

### 4.3 MAC层处理

**文件位置**: `openair2/NR_PHY_INTERFACE/NR_IF_Module.c`, `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler_ulsch.c`

| 函数名 | 行号 | 功能描述 |
|--------|------|----------|
| `NR_UL_indication` | 398 | 上行指示处理总入口 |
| `handle_nr_ulsch` | 152 | ULSCH indication处理 |
| `nr_rx_sdu` | 1074 | MAC SDU接收处理 |
| `nr_process_mac_pdu` | 372 | MAC PDU解析 |
| `handle_nr_uci` | 87 | UCI处理(HARQ-ACK等) |

**调用链**:
```c
NR_UL_indication()
  → handle_nr_rach()
  → handle_nr_uci()                      // HARQ-ACK处理
  → handle_nr_ulsch()
    → nr_rx_sdu()
      → nr_process_mac_pdu()
        → nr_mac_rlc_data_ind()          // 递交RLC层
```

### 4.4 RLC层处理

**文件位置**: `openair2/LAYER2/nr_rlc/nr_rlc_oai_api.c`

| 函数名 | 行号 | 功能描述 |
|--------|------|----------|
| `nr_mac_rlc_data_ind` | 163 | MAC向RLC递交数据 |
| `deliver_sdu` | 373 | RLC向PDCP递交SDU |

**延时来源**:
- **RLC AM模式重组** - 等待缺失PDU，t-Reassembly定时器
- RLC层锁竞争

### 4.5 PDCP层处理

**文件位置**: `openair2/LAYER2/nr_pdcp/nr_pdcp_oai_api.c`

| 函数名 | 行号 | 功能描述 |
|--------|------|----------|
| `nr_pdcp_data_ind` | - | PDCP数据指示入口 |
| `do_pdcp_data_ind` | 249 | PDCP数据处理实现 |
| `deliver_sdu_drb` | 411 | DRB SDU递交 |
| `pdcp_data_ind_thread` | 286 | PDCP数据处理线程 |

**延时来源**:
- 加解密操作
- 完整性验证
- PDCP重排序

### 4.6 SDAP和GTP-U

**文件位置**: `openair2/SDAP/nr_sdap/nr_sdap_entity.c`, `openair3/ocp-gtpu/gtp_itf.h`

| 函数名 | 功能描述 |
|--------|----------|
| `sdap_data_ind` | SDAP数据指示入口 |
| `nr_sdap_rx_entity` | SDAP接收实体处理 |
| `gtpv1uSendDirect` | GTP-U直接发送 |

---

## 5. MAC层调度器

### 5.1 主调度函数

**文件位置**: `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler.c` (行147-268)

`gNB_dlsch_ulsch_scheduler()` 是gNB MAC层的主调度入口，每个slot被调用一次：

```c
gNB_dlsch_ulsch_scheduler()
├── NR_SCHED_LOCK()                    // 获取调度锁
├── clear_nr_nfapi_information()       // 清理NFAPI信息
├── nr_mac_update_timers()             // 更新定时器
├── schedule_nr_mib()                  // 调度MIB
├── schedule_nr_sib1()                 // 调度SIB1
├── schedule_nr_prach()                // 调度PRACH
├── nr_csirs_scheduling()              // 调度CSI-RS
├── nr_csi_meas_reporting()            // 调度CSI测量上报
├── nr_schedule_srs()                  // 调度SRS
├── nr_schedule_RA()                   // 调度RA过程
├── nr_schedule_ulsch()                // 上行调度
├── nr_schedule_ue_spec()              // 下行调度
├── nr_sr_reporting()                  // SR上报
├── nr_schedule_pucch()                // 调度PUCCH
└── NR_SCHED_UNLOCK()                  // 释放调度锁
```

### 5.2 下行调度 (DLSCH)

**文件位置**: `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler_dlsch.c`

| 函数名 | 功能说明 |
|--------|----------|
| `nr_schedule_ue_spec()` | DL调度主入口 |
| `nr_dlsch_preprocessor()` | DL预处理器 |
| `pf_dl()` | Proportional Fair下行调度算法 |
| `allocate_dl_retransmission()` | 分配DL HARQ重传资源 |
| `update_dlsch_buffer()` | 更新DL缓冲区状态 |
| `post_process_dlsch()` | DL调度后处理 |

**调度决策流程**:
```
1. 检查HARQ重传队列 (retrans_dl_harq)
2. 更新DL缓冲区状态 (查询RLC层数据量)
3. 计算PF系数: coeff_ue = tbs / dl_thr_ue
4. 按PF系数排序UE
5. 分配资源 (CCE, PUCCH, PRB)
6. 填充PDU (post_process_dlsch)
```

### 5.3 上行调度 (ULSCH)

**文件位置**: `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler_ulsch.c`

| 函数名 | 功能说明 |
|--------|----------|
| `nr_schedule_ulsch()` | UL调度主入口 |
| `pf_ul()` | Proportional Fair上行调度算法 |
| `allocate_ul_retransmission()` | 分配UL HARQ重传资源 |
| `nr_UE_is_to_be_scheduled()` | 判断UE是否需要调度 |
| `nr_ue_max_mcs_min_rb()` | 根据PHR调整MCS和RB |

**UE调度判断条件** (`nr_UE_is_to_be_scheduled()`):
```c
// 返回true的条件:
// (1) UE有待发送数据: estimated_ul_buffer > sched_ul_bytes
// (2) 存在调度请求(SR): sched_ctrl->SR
// (3) 长时间未调度: diff >= ulsch_max_frame_inactivity * slots_per_frame
```

### 5.4 HARQ管理

**文件位置**: `openair2/LAYER2/NR_MAC_gNB/gNB_scheduler_uci.c`

| 函数名 | 功能说明 |
|--------|----------|
| `handle_dl_harq()` | 处理DL HARQ ACK/NACK反馈 |
| `finish_nr_dl_harq()` | 完成DL HARQ进程 |
| `abort_nr_dl_harq()` | 中止DL HARQ进程 |
| `finish_nr_ul_harq()` | 完成UL HARQ进程 |
| `abort_nr_ul_harq()` | 中止UL HARQ进程 |

**HARQ重传延时影响**:
- 每次DL重传增加: K1 + 1个slot
- 每次UL重传增加: K2 + 1个slot
- 典型K1 = 1-8 slots, K2 = 2-4 slots
- max_harq_round = 4 (默认)

---

## 6. PHY层处理

### 6.1 LDPC编码/解码

**文件位置**: `openair1/PHY/CODING/nrLDPC_coding/`

#### 编码函数

| 函数名 | 复杂度 | 说明 |
|--------|--------|------|
| `nrLDPC_coding_encoder()` | O(C * K) | 顶层编码接口 |
| `ldpc8blocks()` | O(K * Zc) | 并行处理8个码块 |
| `LDPCencoder()` | O(K * n_rows * Zc) | 单码块编码核心 |
| `nr_rate_matching_ldpc()` | O(E) | 速率匹配 |

#### 解码函数

| 函数名 | 复杂度 | 说明 |
|--------|--------|------|
| `nrLDPC_coding_decoder()` | O(C * iterations) | 顶层解码接口 |
| `nr_process_decode_segment()` | O(K * Zc * iter) | 单段解码任务 |
| `LDPCdecoder()` | O(numMaxIter * K * Zc) | 解码核心 |

**并行化**: 使用线程池，每8个码块一个编码任务，每个码块一个解码任务

### 6.2 Polar编码/解码

**文件位置**: `openair1/PHY/CODING/nrPolar_tools/`

| 函数名 | 复杂度 | 说明 |
|--------|--------|------|
| `polar_encoder()` | O(N * log(N)) | Polar编码 |
| `polar_encoder_fast()` | O(N) with LUT | 优化编码器 |
| `polar_decoder()` | O(L * N * log(N)) | SCL解码器 |

主要用于控制信道 (PDCCH/PBCH)

### 6.3 OFDM调制/解调

**文件位置**: `openair1/PHY/MODULATION/ofdm_mod.c`

| 函数名 | 复杂度 | 说明 |
|--------|--------|------|
| `PHY_ofdm_mod()` | O(N * log(N)) per symbol | OFDM调制 |
| `nr_normal_prefix_mod()` | O(14 * N * log(N)) per slot | NR OFDM调制 |
| `idft()` / `dft()` | O(N * log(N)) | DFT变换 |

FFT大小: 128, 256, 512, 1024, 2048, 4096 (对应不同带宽)

### 6.4 信道估计

**文件位置**: `openair1/PHY/NR_ESTIMATION/nr_ul_channel_estimation.c`

| 函数名 | 说明 |
|--------|------|
| `nr_pusch_antenna_processing()` | PUSCH天线处理和信道估计 |
| `nr_est_delay()` | 时延估计 |

### 6.5 MIMO预编码/检测

**文件位置**: `openair1/PHY/NR_TRANSPORT/nr_ulsch_demodulation.c`

| 函数名 | 说明 |
|--------|------|
| `nr_ulsch_channel_compensation()` | 信道补偿 (MRC) |
| `nr_ulsch_det_HhH()` | ZF检测器计算 |
| `nr_layer_mapping()` | 层映射 |

---

## 7. 线程模型与时序

### 7.1 主处理线程链

```
ru_thread ─→ rx_rf ─→ feprx ─→ L1_tx_out队列 ─→ L1_tx_thread ─→ tx_func
                                                                    │
                                                                    v
                                                              resp_L1队列
                                                                    │
                                                                    v
                                                        L1_rx_thread ─→ rx_func
                                                                    │
                                                                    v
                                                              NR_UL_indication
                                                                    │
                                                                    v
                                                              调度器
```

### 7.2 关键线程

| 线程 | 文件位置 | 功能 |
|------|----------|------|
| `ru_thread` | `executables/nr-ru.c:1025` | RU主线程，RF接收 |
| `L1_tx_thread` | `executables/nr-gnb.c:162` | L1发送处理 |
| `L1_rx_thread` | `executables/nr-gnb.c:145` | L1接收处理 |
| `gtpv1uReceiver` | `openair3/ocp-gtpu/gtp_itf.cpp` | GTP-U接收 |
| `rlc_data_req_thread` | `openair2/LAYER2/nr_pdcp/` | RLC请求处理 |
| `pdcp_data_ind_thread` | `openair2/LAYER2/nr_pdcp/` | PDCP指示处理 |

### 7.3 线程同步机制

#### notifiedFIFO
```c
typedef struct notifiedFIFO_s {
  notifiedFIFO_elt_t *outF;      // 队列出口
  notifiedFIFO_elt_t *inF;       // 队列入口
  pthread_mutex_t lockF;         // 互斥锁
  pthread_cond_t notifF;         // 条件变量
} notifiedFIFO_t;
```
- `pushNotifiedFIFO`: 入队 + `pthread_cond_signal`
- `pullNotifiedFIFO`: 阻塞等待 + `pthread_cond_wait`

#### 线程池
**文件位置**: `common/utils/threadPool/thread-pool.c`
- 支持工作窃取 (work stealing)
- 用于LDPC编解码并行化

### 7.4 时间戳驱动

**sl_ahead参数**: 定义TX相对于RX的slot偏移
```c
proc->timestamp_tx = proc->timestamp_rx;
for (int i = proc->tti_rx; i < proc->tti_rx + ru->sl_ahead; i++)
  proc->timestamp_tx += get_samples_per_slot(...);
```
- 典型值: 2-6个slot
- 直接影响整体处理延时预算

### 7.5 处理时序图

```
时间轴 (slot n)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

RU层:   [rx_rf] ──→ [feprx] ───────────────→ [feptx] ──→ [tx_rf]
            │                                     ↑
            v                                     │
L1层:   [L1_tx_out] ──→ [tx_func] ──────────→ [ru_tx_func]
                           │                       ↑
                           v                       │
        [resp_L1] ──→ [rx_func] ──→ [PUSCH解码] ──┘
                          │              │
                          v              v
MAC层:  [NR_slot_indication] ← ── [NR_UL_indication]
        (DL调度)                  (UL处理回调)
                          │
                          v
                  [gNB_dlsch_ulsch_scheduler]

时间关系:
slot(n)_RX ──[sl_ahead slots]──→ slot(n+sl_ahead)_TX
```

---

## 附录：关键函数速查表

### 下行路径关键函数

| 函数 | 文件 | 功能 |
|------|------|------|
| `gtpv1uReceiver` | ocp-gtpu/gtp_itf.cpp:1314 | GTP-U接收 |
| `nr_sdap_tx_entity` | nr_sdap_entity.c | SDAP发送 |
| `nr_pdcp_data_req_drb` | nr_pdcp_oai_api.c | PDCP发送 |
| `nr_rlc_data_req` | nr_rlc_oai_api.c:260 | RLC入队 |
| `gNB_dlsch_ulsch_scheduler` | gNB_scheduler.c:147 | MAC调度 |
| `nr_schedule_ue_spec` | gNB_scheduler_dlsch.c | DL UE调度 |
| `phy_procedures_gNB_TX` | phy_procedures_nr_gNB.c:254 | PHY TX处理 |
| `nr_dlsch_encoding` | nr_dlsch_coding.c:106 | DLSCH编码 |

### 上行路径关键函数

| 函数 | 文件 | 功能 |
|------|------|------|
| `rx_func` | nr-gnb.c:178 | RX处理入口 |
| `phy_procedures_gNB_uespec_RX` | phy_procedures_nr_gNB.c:862 | PHY RX处理 |
| `nr_ulsch_decoding` | nr_ulsch_decoding.c:112 | ULSCH解码 |
| `NR_UL_indication` | NR_IF_Module.c:398 | UL指示处理 |
| `nr_rx_sdu` | gNB_scheduler_ulsch.c:1074 | MAC SDU接收 |
| `nr_mac_rlc_data_ind` | nr_rlc_oai_api.c:163 | RLC数据指示 |
| `nr_pdcp_data_ind` | nr_pdcp_oai_api.c | PDCP数据指示 |
| `gtpv1uSendDirect` | gtp_itf.h:125 | GTP-U发送 |

---

*文档生成日期: 2026-02-03*
*基于OAI develop分支分析*
