This is a listing of the higher/medium level requirements that were chosen at the beginning of the design process for FDS Online. 

**Product Perspective**

FDS Online is the premier FDS community solution with a RESTful API for FDS users that want an easy user interface or cURL to add a job to run, run jobs, download the results of jobs, see the statuses of the jobs, pause a job, remove a job, cancel a job, and kill a job. This is primarily created for Windows platforms, but could see use on other platforms. Security for your own job database will be given out through Authentication API tokens.  

**General Requirements**
 <table style="width:100%">
  <tr>
    <td><b>Requirement #</b></td>
    <td><b>Ranking</b></td>
    <td><b>Requirement</b></td>
  </tr>
  <tr>
    <td>1</td>
    <td>Required</td>
    <td>RESTful API for remotely FDS jobs</td>
  </tr>
 <tr>
    <td>2</td>
    <td>Required</td>
    <td>Permissive open source license</td>
  </tr>
 <tr>
    <td>3</td>
    <td>Required</td>
    <td>Runs on Windows</td>
  </tr>
</table> 


**Key Features**
<table style="width:100%">
  <tr>
    <td><b>Requirement #</b></td>
    <td><b>Ranking</b></td>
    <td><b>Requirement</b></td>
  </tr>
  <tr>
    <td>4</td>
    <td>High</td>
    <td>RESTful API that sends JSON</td>
  </tr>
 <tr>
    <td>5</td>
    <td>High</td>
    <td>Launch FDS Jobs, get status, download results</td>
  </tr>
 <tr>
    <td>6</td>
    <td>Medium</td>
    <td>Cancel jobs and kill jobs</td>
  </tr>
<tr>
    <td>7</td>
    <td>High</td>
    <td>Enqueue multiple jobs</td>
  </tr>
 <tr>
    <td>8</td>
    <td>High</td>
    <td>Browser client to manage jobs and monitor progress</td>
  </tr>
 <tr>
    <td>9</td>
    <td>Medium</td>
    <td>Support multiple run modes single process, and multi-process via MPI</td>
  </tr>
<tr>
    <td>10</td>
    <td>Low</td>
    <td>Pause and resume jobs</td>
  </tr>
</table> 

**Extra Features**
1 is highest ranking.
 <table style="width:100%">
  <tr>
    <td><b>Requirement #</b></td>
    <td><b>Ranking</b></td>
    <td><b>Requirement</b></td>
  </tr>
  <tr>
    <td>11</td>
    <td>1</td>
    <td>Run a job from browsers client</td>
  </tr>
 <tr>
    <td>12</td>
    <td>1</td>
    <td>Results preview via smokeview scripting</td>
  </tr>
 <tr>
    <td>13</td>
    <td>1</td>
    <td>Result preview with via HRR graph</td>
  </tr>
 <tr>
    <td>14</td>
    <td>2</td>
    <td>HTTPS support</td>
  </tr>
<tr>
    <td>15</td>
    <td>2</td>
    <td>Authentication</td>
  </tr>
<tr>
    <td>16</td>
    <td>3</td>
    <td>Load monitoring and CPU count querying</td>
  </tr>
<tr>
    <td>17</td>
    <td>3</td>
    <td>Auto benchmarking on sample FDS problem</td>
  </tr>
<tr>
    <td>18</td>
    <td>4</td>
    <td>Target remote machines for mpiexec runs</td>
  </tr>
</table> 



