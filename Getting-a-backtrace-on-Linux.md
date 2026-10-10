# If you can reproduce a crash or hang:
- [Download](https://mpc-qt.github.io/downloads) the mpc-qt executable and the symbols file and extract the two files in the same folder
- Open a terminal window
- Type `gdb [path of the mpc-qt executable you extracted in the first step]`
- Type `r` then press enter to run mpc-qt
- Type `y` then press enter when asked to enable debuginfod
- Reproduce the crash or hang
- - If it's a hang, press ctrl+c in the terminal once mpc-qt hangs
- Type `bt` then press enter
- Select and copy (ctrl+c or ctrl+shift+c) the stack section in the terminal

To paste the stack trace in a GitHub comment, click twice the code button before pasting the stack trace, and again twice after it so that there are four ` characters both on the lines before and after the stack trace.

Example of a (not very useful) stack trace without line numbers (default build):

````
>>> bt
#0  0x00007ffff5aade22 in ??? () at /usr/lib/libc.so.6
#1  0x00007ffff5aa1fda in ??? () at /usr/lib/libc.so.6
#2  0x00007ffff5aa2024 in ??? () at /usr/lib/libc.so.6
#3  0x00007ffff5b1c5a6 in ppoll () at /usr/lib/libc.so.6
#4  0x00007ffff1665e04 in ??? () at /usr/lib/libglib-2.0.so.0
#5  0x00007ffff1665ee5 in g_main_context_iteration () at /usr/lib/libglib-2.0.so.0
#6  0x00007ffff643c5e2 in QEventDispatcherGlib::processEvents(QFlags<QEventLoop::ProcessEventsFlag>) () at /usr/lib/libQt6Core.so.6
#7  0x00007ffff61744b6 in QEventLoop::exec(QFlags<QEventLoop::ProcessEventsFlag>) () at /usr/lib/libQt6Core.so.6
#8  0x00007ffff616c7c1 in QCoreApplication::exec() () at /usr/lib/libQt6Core.so.6
#9  0x000055555563897a in Flow::run() ()
#10 0x00005555555bd0b5 in main ()
````

Example of a good stack trace with line numbers (debug symbols file (`mpc-qt.dbg`) in the same folder):

````
>>> bt
#0  0x00007ffff5aade22 in ??? () at /usr/lib/libc.so.6
#1  0x00007ffff5aa1fda in ??? () at /usr/lib/libc.so.6
#2  0x00007ffff5aa2024 in ??? () at /usr/lib/libc.so.6
#3  0x00007ffff5b1c5a6 in ppoll () at /usr/lib/libc.so.6
#4  0x00007ffff1665e04 in ??? () at /usr/lib/libglib-2.0.so.0
#5  0x00007ffff1665ee5 in g_main_context_iteration () at /usr/lib/libglib-2.0.so.0
#6  0x00007ffff643c5e2 in QEventDispatcherGlib::processEvents(QFlags<QEventLoop::ProcessEventsFlag>) () at /usr/lib/libQt6Core.so.6
#7  0x00007ffff61744b6 in QEventLoop::exec(QFlags<QEventLoop::ProcessEventsFlag>) () at /usr/lib/libQt6Core.so.6
#8  0x00007ffff616c7c1 in QCoreApplication::exec() () at /usr/lib/libQt6Core.so.6
#9  0x000055555563897a in Flow::run (this=this@entry=0x7fffffffd5d0) at /home/runner/work/mpc-qt/mpc-qt/main.cpp:407
#10 0x00005555555bd0b5 in main (argc=<optimized out>, argv=<optimized out>) at /home/runner/work/mpc-qt/mpc-qt/main.cpp:98
````

# If the hang happens rarely, once it happens:
- Open a terminal window
- Type `sudo -E gdb -p $(pidof mpc-qt)`
- Enter your account password
- Type `c` then press enter

Then proceed like above starting from "If it's a hang".

# If the problem happens in a different thread:
Replace `bt` by `thread apply all bt`