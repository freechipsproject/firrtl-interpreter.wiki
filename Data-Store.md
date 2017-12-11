## Introduction
The DataStore class stores the entire state of the circuit with the exception of any state information that is used within a black box. The data is store as logical integers but are segregated based on size.  For optimization reasons data is stored in separate arrays depending on the bitWidth of the corresponding signal.

| Signal Bit Width | Internal Threshold Name | Scala Storage Type |
| -------- | ------ | ------ |
| <= 31 | DataSize.IntThreshold | Int |
| <= 63 | DataSize.LongThreshold | Long |
| > 63 | -- | BigInt |

