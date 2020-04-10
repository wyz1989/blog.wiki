## mapreduce.task.timeout 
> 这个参数是设置task的超时时间，默认是3000000毫秒，如果一个task在设置时间内没有读数据也没有写数据，则会被Kill掉。<br>
> [注意]：改参数不能设置过长也不能设置过短<br>
1. 设置过短
> 对于执行慢的任务，设置过短的timeout时间，则很容易被kill掉，报task stuck 错误；
2. 设置过长

hadoop源码显示Heartbeat（心跳）间隔值为默认取task.timeout的百分之一，任务以该间隔上报心跳; 同时还要一个task stuck timeout的参数，默认是1200s，如果任务在1200s不上报心跳，则任务会被Kill掉；当task.timeout设置过大的话，导致heartbeat的间隔时间过长超过1200s，则任务被kill掉，报taskTimedOut错误
```    
  public static long getTaskProgressReportInterval(final Configuration conf) {
    long taskHeartbeatTimeOut = conf.getLong(
        MRJobConfig.TASK_TIMEOUT, MRJobConfig.DEFAULT_TASK_TIMEOUT_MILLIS);
    return conf.getLong(MRJobConfig.TASK_PROGRESS_REPORT_INTERVAL,
        (long) (TASK_REPORT_INTERVAL_TO_TIMEOUT_RATIO * taskHeartbeatTimeOut));
  }
```
## mapreduce.map.speculative
> 开启推测执行， AM检测到任务执行慢会重启另外一个任务执行
## mapreduce.input.fileinputformat.split.maxsize/mapreduce.input.fileinputformat.split.minsize
> map任务数据切分大小控制
## mapreduce.job.split.metainfo.maxsize
> 在文件比较细碎比较多的时候，可以适当设置大一点


