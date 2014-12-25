#Sources
Essentially, there are two types of logs, that are captured and presented inside Visual Studio:
 * application's standard output (aka console logs),
 * and slog2 messages.

Fortunately none of them requires application running with debugger attached. That's why if you believe debugging is too slow and you know, that the crucial part of your code is wrapped with proper logs, you might simply run it via Visual Studio.

##Usage - console logs
Suggested way of publishing console logs, is to call following code, whenever anything should appear in logs:

```c
fprintf(stdout, message);
fflush(stdout);
```

If you don't flush the standard output after printing it will be cached and sent from application to the plugin with a delay. For small applications, that produce almost no log it might mean, it will be send at exit.
Message should already contain Window's style line ending.

From the process perspective, at launch time, the standard output was redirected to a file:

```
 <app_sandbox>/logs/log
```

> For example: */accounts/1000/appdata/pl.codetitans.pomidorro.testDev_s_pomidorrodd0d2f21/logs/log*

##Usage - slog2

Slog2 is a bit more sophisticated logger. Maybe because it monitors everything since last device boot and it guarantees that logs were persistently stored.

Configuration is for sure a bit more complicated. See the [docs](http://developer.blackberry.com/native/reference/core/com.qnx.doc.neutrino.lib_ref/topic/s/slog2_register.html), but it pays off, when reliable solution is about to be used. By default only some system APIs (like: bsp_initialize()) generate slog2 messages. To print message manually, following line must be called:

```c
slog2c(buffer_handle, 0, SLOG2_INFO, message);
```
_Buffer_handle_ should be obtained only once, before any logging.

#Limitations

Among the obvious pros of developed logs capturing feature, there are some drawbacks developers should be familiar with. It might save some frustration, in case something is still now working as though under particular conditions.

1) Since console logs is simple _file reader_ continuously checking, if nothing new appeared, be aware that it doesn't monitor the state of the process, to which the log file belongs. What does it mean?
 * Monitoring doesn't automatically close the file, when application finished. 