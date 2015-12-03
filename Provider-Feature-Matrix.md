The tables below indicate which features are supported by which in-tree libfabric providers.  Please update the tables as appropriate if you see a box that hasn't been assessed or an incorrect mark in one of the boxes.


***
### Key

✓ = well supported

\* = limited support (e.g., works but performs poorly or not supported for all
                      endpoint types)

:x: = not supported

` ` (no mark) = provider hasn't been assessed yet for this feature

***

| **Primary Capabilities**   | gni | mxm | psm |  psm2 | sockets | usnic | verbs  |
| -------------------------- |:---:|:---:|:---:|:-----:|:-------:|:-----:|:------:|
| `FI_MSG`                   | ✓   |  ✓  |  ✓  |   ✓   |   ✓     |   ✓   |   ✓    |
| `FI_RMA`                   |     |     |     |       |   ✓     |  :x:  |        |
| `FI_TAGGED`                |     |     |     |       |   ✓     |  :x:  |        |
| `FI_ATOMIC`                |     |     |     |       |   ✓     |  :x:  |        |
| `FI_NAMED_RX_CTX`          |     |     |     |       |   ✓     |  :x:  |        |
| `FI_DIRECTED_RECV`         |     |     |     |       |   ✓     |  :x:  |        |
| `FI_READ`                  |     |     |     |       |   ✓     |  :x:  |        |
| `FI_WRITE`                 |     |     |     |       |   ✓     |  :x:  |        |
| `FI_SEND`                  |     |     |     |       |   ✓     |  \*   |        |
| `FI_RECV`                  |     |     |     |       |   ✓     |  \*   |        |
| `FI_REMOTE_READ`           |     |     |     |       |   ✓     |  :x:  |        |
| `FI_REMOTE_WRITE`          |     |     |     |       |   ✓     |  :x:  |        |

| **Secondary Capabilities** | gni | mxm | psm |  psm2 | sockets | usnic | verbs  |
| -------------------------- |:---:|:---:|:---:|:-----:|:-------:|:-----:|:------:|
| `FI_MULTI_RECV`            |     |     |     |       |   ✓     |  :x:  |        |
| `FI_SOURCE`                |     |     |     |       |   ✓     |   ✓   |        |
| `FI_RMA_EVENT`             |     |     |     |       |   ✓     |  :x:  |        |
| `FI_TRIGGER`               |     |     |     |       |   ✓     |  :x:  |        |
| `FI_FENCE`                 |     |     |     |       |   ✓     |  :x:  |        |

| **Modes**                  | gni | mxm | psm |  psm2 | sockets | usnic | verbs  |
| -------------------------- |:---:|:---:|:---:|:-----:|:-------:|:-----:|:------:|
| `FI_CONTEXT`               | :x: |  ✓  |  ✓  |   ✓   |  :x:    |  :x:  |   ✓    |
| `FI_LOCAL_MR`              | :x: | \*  | \*  |  \*   |  :x:    |   ✓   |  \*    |
| `FI_MSG_PREFIX`            | :x: | :x: | :x: |  :x:  |  :x:    |   ✓   |  :x:   |
| `FI_ASYNC_IOV`             | :x: | :x: | :x: |  :x:  |  :x:    |  :x:  |  :x:   |
| `FI_RX_CQ_DATA`            | :x: | :x: | :x: |  :x:  |  :x:    |  :x:  |   ✓    |

| **Endpoint Types**         | gni | mxm | psm |  psm2 | sockets | usnic | verbs  |
| -------------------------- |:---:|:---:|:---:|:-----:|:-------:|:-----:|:------:|
| `FI_EP_DGRAM`              |  ✓  |     |     |       |   ✓     |   ✓   |        |
| `FI_EP_MSG`                |  ✓  |     |     |       |   ✓     |  \*   |        |
| `FI_EP_RDM`                |  ✓  |     |     |       |   ✓     |  \*   |        |
