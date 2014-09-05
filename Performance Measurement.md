There is a mechanism to time marked sections of code. It uses macros so that it can be completely disabled at compile time, though the overhead should be very small. Enable it using `-DTIMER` in `make_head.h`. It works both in serial and in parallel, where it reports from MPI rank 0.

Mark sections of code with a matching pair of `TIMER_START("label");` and `TIMER_STOP("label");` to time them. A timing log is written to standard error output, redirect that to a suitable file. Create a timing report from the log using `python/bin/process-timer`.

Some sections of the code are marked, but more markers can be added (very easy) wherever we are interested in performance. Some care is needed to avoid large overhead from timer markers that would be called too frequently, for example in inner loops.

When more detailed performance data is needed, use a dedicated tool like Callgrind or VampirTrace.