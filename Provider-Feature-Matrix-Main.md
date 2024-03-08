The tables below indicate which features are supported by which in-tree libfabric providers.


***
### Key

✓ = well supported

\* = limited support (e.g., not supported for all endpoint types or not optimal for performance)

:x: = not supported

U = supported through utility provider(s)

R = required mode bit

O = optional mode bit

H = required mode bit for HMEM support

` ` (no mark) = not applicable or not needed

? = provider hasn't been assessed yet for this feature

C = same as that of Core provider.

***
| **Endpoint Types**         |psm2|rxd|rxm|shm|tcp|udp|verbs|efa|ucx|psm3|opx|cxi|
| -------------------------- |:--:|:-:|:-:|:-:|:-:|:-:|:---:|:-:|:-:|:--:|:-:|:-:|
| `FI_EP_DGRAM`              |✓   |:x:|:x:|:x:|:x:|✓  |\*  |✓  |:x:|✓   |\* |:x:|
| `FI_EP_MSG`                |:x: |:x:|:x:|:x:|✓  |:x:|✓   |:x:|:x:|:x: |:x:|:x:|
| `FI_EP_RDM`                |✓   |✓  |✓  |✓  |✓  |U  |U   |✓  |✓ |✓   |✓  |✓ |

| **Primary Caps**   |psm2|rxd|rxm|shm|tcp|udp|verbs|efa|ucx|psm3|opx|cxi|
| ------------------ |:--:|:-:|:-:|:-:|:-:|:-:|:---:|:-:|:-:|:--:|:-:|:-:|
| `FI_ATOMIC`        |✓  |✓  |✓  |✓ |:x:|:x:|\*   |:x:|:x:|✓   |✓  |✓ |
| `FI_COLLECTIVE`    |    |   |✓  |   |   |   |     |   |:x:|   |:x:|✓ |
| `FI_DIRECTED_RECV` |✓   |✓ |✓  |✓ |✓  |:x:|:x:  |✓  |:x:|✓   |✓  |✓ |
| `FI_HMEM`          |:x: |:x:|✓ | ✓ |:x:|:x:|  ✓ |✓  |✓  |✓   |✓  |✓ |
| `FI_MSG`           |✓  |✓  |✓ |✓  |✓  |✓  |✓   |✓  |✓  |✓   |✓  |✓ |
| `FI_MULTICAST`     |:x: |:x:|:x:|:x:|:x:|\* |:x:  |:x:|:x:|:x: |:x:|:x:|
| `FI_NAMED_RX_CTX`  |✓  |:x:|:x:|:x:|:x: |:x:|:x:  |:x:|:x:|✓   |:x:|✓ |
| `FI_RMA`           |✓  |✓  |✓ |✓  |✓  |:x:|\*   |\* |✓  |✓   |✓  |✓ |
| `FI_TAGGED`        |✓  |✓  |✓ |✓  |✓  |:x:|\*   |\* |✓  |✓   |✓  |✓ |

| **Primary Mods**   |psm2|rxd|rxm|shm|tcp|udp|verbs|efa|ucx|psm3|opx|cxi|
| ------------------ |:--:|:-:|:-:|:-:|:-:|:-:|:---:|:-:|:-:|:--:|:-:|:-:|
| `FI_READ`          |✓  |✓  |✓ |✓  |✓  |:x:|✓   |✓  |✓  |✓  |✓  |✓  |
| `FI_RECV`          |✓  |✓  |✓ |✓  |✓  |✓  |✓   |✓  |✓  |✓  |✓  |✓  |
| `FI_REMOTE_READ`   |✓  |✓  |✓ |✓  |✓  |:x:|✓   |\* |✓  |✓  |✓  |✓  |
| `FI_REMOTE_WRITE`  |✓  |✓  |✓ |✓  |✓  |:x:|✓   |\* |✓  |✓  |✓  |✓  |
| `FI_SEND`          |✓  |✓  |✓ |✓  |✓  |✓  |✓   |\* |✓  |✓  |✓  |✓  |
| `FI_WRITE`         |✓  |✓  |✓ |✓  |✓  |:x:|✓   |\* |✓  |✓  |✓  |✓  |

| **Secondary Caps** |psm2|rxd|rxm|shm|tcp|udp|verbs|efa|ucx|psm3|opx|cxi|
| ------------------ |:--:|:-:|:-:|:-:|:-:|:-:|:---:|:-:|:-:|:--:|:-:|:-:|
| `FI_FENCE`         |:x: |:x:|:x:|:x:|:x:|:x:|:x:  |:x:|:x:|:x: |:x:|✓ |
| `FI_LOCAL_COMM`    |✓  | C | C |✓  |✓  |✓ |✓    |✓  |✓  |✓  |✓  |✓ |
| `FI_MULTI_RECV`    |✓  |✓  |✓  |✓ |✓  |:x:|\*   |✓  |✓  |✓  |\*  |✓ |
| `FI_REMOTE_COMM`   |✓  |✓  |C  |:x:|✓  |✓ |✓   |✓  |✓  |✓   |✓  |✓ |
| `FI_RMA_EVENT`     |✓  |✓  |:x:|✓  |✓  |   |:x:  |:x:|:x:|✓   |?  |✓ |
| `FI_RMA_PMEM`      |:x:|:x: |:x:|:x:|✓  |:x:|:x:  |:x:|:x:|:x: |:x:|:x:|
| `FI_SHARED_AV`     |✓  |:x: |:x:|:x:|:x:|   |     |:x:|:x:|✓  |?  |:x:|
| `FI_SOURCE`        |✓  |✓  |✓  |✓ |✓  |✓  |:x:  |✓  |:x:|✓  |✓  |✓ |
| `FI_SOURCE_ERR`    |✓  |   | ? |:x:|:x:|?  | ?   |\* |:x:|✓   |?  |✓ |
| `FI_TRIGGER`       |✓  |   |:x:|:x:|:x:|:x:|:x:  |:x:|:x:|✓   |?  |✓ |

| **Modes**              |psm2|rxd|rxm|shm|tcp|udp|verbs|efa|ucx|psm3|opx|cxi|
| ---------------------- |:--:|:-:|:-:|:-:|:-:|:-:|:---:|:-:|:-:|:--:|:-:|:-:|
| `FI_ASYNC_IOV`         |    |   |   |   |   |   |     |   |   |    | R |   |
| `FI_BUFFERED_RECV`     |    |   |   |   |   |   |     |   |   |    |   |   |
| `FI_CONTEXT`           | R  |   |O  |   |   |   |     |   |   | R  |   |   |
| `FI_CONTEXT2`          |    |   |   |   |   |   |     |   |   |    | R |   |
| `FI_LOCAL_MR (compat)` |    |   |O  |   |   |   |R    |   |   |    |   |   |
| `FI_MSG_PREFIX`        |    |   |   |   |   |   |     |   |   |    |   |   |
| `FI_RX_CQ_DATA`        |    |   |   |   |   |   |R    |   |   |    |   |   |

| **MR Modes**              |psm2|rxd|rxm|shm|tcp|udp|verbs|efa|ucx|psm3|opx|cxi|
| ------------------------- |:--:|:-:|:-:|:-:|:-:|:-:|:---:|:-:|:-:|:--:|:-:|:-:|
| `FI_MR_ALLOCATED`         |    |   |C  |   |   |   |R    |R  |R  |    |   |O  |
| `FI_MR_ENDPOINT`          |    |   |   |   |   |   |     |   |   |    |   |R  |
| `FI_MR_HMEM`              |    |   |   |   |   |   |H    |   |   |    |   |   |
| `FI_MR_LOCAL`             |    |   |C  |   |   |   |R    |   |   |    |   |   |
| `FI_MR_PROV_KEY`          |    |   |C  |   |   |   |R    |R  |R  |    |   |O  |
| `FI_MR_MMU_NOTIFY`        |    |   |   |   |   |   |     |   |   |    |   |   |
| `FI_MR_RAW`               |    |   |   |   |   |   |     |   |R  |    |   |   |
| `FI_MR_RMA_EVENT`         |    |   |   |   |   |   |     |   |   |    |   |   |
| `FI_MR_VIRT_ADDR`         |    |   |C  |O  |   |   |R    |R  |R  |    |   |   |
| `FI_MR_BASIC (compat)`    |✓   |   |✓  |:x:|O  |:x:|✓   |✓  |✓  |✓  |   |   |
| `FI_MR_SCALABLE (compat)` |✓   |   |C  |✓  |O  |✓  |:x: |:x: |:x:|✓  | ✓ |   |


| **Additional Features**      |psm2|rxd|rxm|shm|tcp|udp|verbs|efa|ucx|psm3|opx|cxi|
| ---------------------------- |:--:|:-:|:-:|:-:|:-:|:-:|:---:|:-:|:-:|:--:|:-:|:-:|
| FABRIC_DIRECT                |✓   |   |:x:|:x:|:x:|:x:|:x:  |:x:|:x:|✓   |✓  |:x:|
| FI_RM_ENABLED                |✓   |   |✓ |✓  |✓  |✓ |\*   |:x:|:x:|✓   |✓  |✓ |
| Scalable endpoints           |✓   |   |:x:|:x:|:x:|:x:|:x:  |:x:|:x:|✓   |:x:|:x:|
| Counters (local operations)  |✓   |✓  |✓ |✓  |✓  |:x:|\*   |\* |✓  |✓   |✓  |✓ |
| Counters (remote operations) |✓   |✓  |  |✓  |✓  |:x:|     |   |:x:|✓   |✓  |✓ |

***
Note: The following providers are supported and maintained, but feature frozen: bgq, psm, and sockets.  See the v1.8 provider feature matrix for API support details.  Out of tree and closed source providers are not listed.  Please contact those vendors directly.