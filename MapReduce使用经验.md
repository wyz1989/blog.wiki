## mapreduce.task.timeout 
> 这个参数是设置task的超时时间，默认是3000000毫秒，如果一个task在设置时间内没有读数据也没有写数据，则会被Kill掉。<br>
> [注意]：改参数不能设置过长也不能设置过短<br>
1. 设置过短
2. 设置过长

```    
  public static long getTaskProgressReportInterval(final Configuration conf) {
    long taskHeartbeatTimeOut = conf.getLong(
        MRJobConfig.TASK_TIMEOUT, MRJobConfig.DEFAULT_TASK_TIMEOUT_MILLIS);
    return conf.getLong(MRJobConfig.TASK_PROGRESS_REPORT_INTERVAL,
        (long) (TASK_REPORT_INTERVAL_TO_TIMEOUT_RATIO * taskHeartbeatTimeOut));
  }
```

