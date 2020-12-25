# calendar.timegm() 与 time.mktime() 生成时间戳区别

> * time.mktime() 假设传递的元组是本地时间
> * calendar.timegm() 假设它是 GMT / UTC。