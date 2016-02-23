This is a listing of the higher/medium level requirements that were chosen at the beginning of the design process for FDS Online. 

**Product Perspective**

FDS Online is the premier FDS community solution with a RESTful API for FDS users that want an easy user interface or cURL to add a job to run, run jobs, download the results of jobs, see the statuses of the jobs, pause a job, remove a job, cancel a job, and kill a job. This is primarily created for Windows platforms, but could see use on other platforms. Security for your own job database will be given out through Authentication API tokens.  

**General Requirements**

Requirement #	Ranking	       Requirement
1	        Required       RESTful API for remotely FDS jobs
2	        Required       Permissive open source license
3	        Required       Runs on Windows

**Key Features**

Requirement #	Ranking	       Requirement
4	        High	       RESTful API that sends JSON
5	        High	       Launch FDS Jobs, get status, download results
6	        Medium	       Cancel jobs and kill jobs
7	        High	       Enqueue multiple jobs
8	        High	       Browser client to manage jobs and monitor progress
9	        Medium	       Support multiple run modes single process, and multi-process via MPI
10	        Low	       Pause and resume jobs.

**Extra Features**
1 is highest ranking.
Requirement #	Ranking	       Requirement
11	        1	       Run a job from browsers client
12	        1	       Results preview via smokeview scripting
13	        1	       Result preview with via HRR graph
14	        2	       HTTPS support
15	        2	       Authentication
16	        3	       Load monitoring and CPU count querying
17	        3	       Auto benchmarking on sample FDS problem
18	        4	       Target remote machines for mpiexec runs
