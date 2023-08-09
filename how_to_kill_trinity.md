If you need to kill the Trinity process for any reason and it's during phase-2, it can be a challenge, because it will retry sub-jobs automatically in case there was a hiccup of some sort (usually involving the file system or resources not keeping pace).  To get around this, you need to be able to kill the parent process that's spawning the sub-jobs.

To find the parent process, you can run:

     ps axjf

and search for the Trinity job.

Once you have that process ID, you can run:

     kill -9 $pid


Another way to do it is to try to kill all jobs that have Trinity in the name, which can be done like so (as a last resort):

     ps auxww | grep Trinity | awk '{ print $2;}' | xargs -n1 -I {} kill -9 {}



