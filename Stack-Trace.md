To end up with useful stack trace you should build the application yourself. It will take you around 20 minutes.
Please follow the instructios [here](https://github.com/maxrd2/subtitlecomposer/wiki/Building-from-sources)

#### 1. Load the app through the `gdb` debugger
Open shell/terminal and execute following (assuming you have built and installed the app under `$HOME/subtitlecomposer`):
```bash
gdb $HOME/subtitlecomposer/bin/subtitlecomposer
```

#### 2. Start the application by executing `run` command
```
Reading symbols from /home/max/subtitlecomposer/bin/subtitlecomposer...
(gdb) run
Starting program: /home/max/subtitlecomposer/bin/subtitlecomposer
```

#### 3. Reproduce the crash/issue
Do whatever steps are necessary to reproduce the crash.

#### 4. Generate stack trace in gdb by executing `bt` command
```
Thread 1 "subtitlecompose" received signal SIGTSTP, Stopped (user).
0x00007ffff1f979ef in poll () from /usr/lib/libc.so.6
(gdb) bt
#0  0x00007ffff1f979ef in poll () at /usr/lib/libc.so.6
#1  0x00007fffed34c170 in  () at /usr/lib/libglib-2.0.so.0
#2  0x00007fffed34c241 in g_main_context_iteration () at /usr/lib/libglib-2.0.so.0
#3  0x00007ffff269ea03 in QEventDispatcherGlib::processEvents(QFlags<QEventLoop::ProcessEventsFlag>) () at /usr/lib/libQt5Core.so.5
#4  0x00007ffff26454ec in QEventLoop::exec(QFlags<QEventLoop::ProcessEventsFlag>) () at /usr/lib/libQt5Core.so.5
#5  0x00007ffff264d326 in QCoreApplication::exec() () at /usr/lib/libQt5Core.so.5
#6  0x00005555556816cf in main(int, char**) (argc=1, argv=0x7fffffffdce8) at ../src/main.cpp:122
```

#### 5. Copy/paste **all** the output lines to the report
When pasting terminal output to github issue please wrap it in code markdown so it's more readable.
Before and after pasting include ` ``` ` characters like this:
````
```
paste terminal output here
```
````