# Boost.Compute-Android wiki
## Benchmark on different devices

* Generate random 10000 numbers to sort

<table style="width:100%">
  <tr>
    <td>Device</td>
    <td>Compute Devices Name</td>
    <td>GPU type</td>
    <td>Compute_units</td>
    <td>Time Cost using compute::sort</td>
    <td>Time Cost using std::sort</td>
  </tr>

  <tr>
    <td>Asus ZenPad Z581C</td>
    <td>Intel(R) HD Graphics</td>
    <td>4</td>
    <td>12</td>
    <td>0.694846 sec</td>
    <td>0.001183</td>
  </tr>

  <tr>
    <td>HTC Desire Eye</td>
    <td>QUALCOMM Adreno(TM)</td>
    <td>4</td>
    <td>4</td>
    <td>1.0061</td>
    <td>0.00234</td>
  </tr>
</table>