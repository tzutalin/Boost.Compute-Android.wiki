# Boost.Compute-Android wiki
## Benchmark on different devices

* Generate random 10000 numbers to sort

```
Device            | Compute Devices Name |  GPU type  | Compute_units | Time Cost using compute::sort | Time Cost using std::sort

Asus ZenPad Z581C | Intel(R) HD Graphics |          4 |            12 |                  0.694846 sec |     0.001183 sec

HTC Desire Eye    |  QUALCOMM Adreno(TM) |          4 |             4 |                    1.0061 sec |     0.00234 sec

```