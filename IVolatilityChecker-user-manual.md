### Setting up parameters
Run  `equivolent.ivbehaviortesting.ivolchecker.editconf('default')` from Matlab command line to set 
 * delta for IV surface cuts
 * start and end dates
 * ttm limits
 * instrument ticker
 * fps for a movie

### Running IVolChecker
Assuming you know both server and database names to connect to use the following command to run IVolChecker
`equivolent.ivbehaviortesting.ivolchecker.run('yourdbname','yourservername','default')`

Example:
`equivolent.ivbehaviortesting.ivolchecker.run('prod_iv_sd_experiments','bubblefur','default')`

