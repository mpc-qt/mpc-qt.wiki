# If you can reproduce a crash or hang:
- Open a terminal window
- Type `gdb mpc-qt`
- Type `y` then press enter
- Type `r` then press enter
- Reproduce the crash or hang
- - If it's a hang, press ctrl+c in the terminal once mpc-qt hangs
- Type `bt` then press enter
- Select and copy (ctrl+c or ctrl+shift+c) the stack section in the terminal

To paste the stack trace in a GitHub comment, click twice the code button before pasting the stack trace, and again twice after it so that there are four ` characters both on the lines before and after the stack trace.

Example of a stack trace without line numbers (default build):
````─── Stack ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
[0] from 0x00007ffff5d1a9b0 in ppoll
[1] from 0x00007ffff1f22327
[2] from 0x00007ffff1ebea55 in g_main_context_iteration
[3] from 0x00007ffff65c22fd in QEventDispatcherGlib::processEvents(QFlags<QEventLoop::ProcessEventsFlag>)
[4] from 0x00007ffff6361ee6 in QEventLoop::exec(QFlags<QEventLoop::ProcessEventsFlag>)
[5] from 0x00007ffff6358f4f in QCoreApplication::exec()
[6] from 0x00005555555e6ef4 in Flow::run()
[7] from 0x00005555555b9fe3 in main
````

# If the hang happens rarely, once it happens:
- Open a terminal window
- Type `pidof -s mpc-qt` to get the process id
- Type `sudo gdb -p [process id]`
- Type `c` then press enter

Then proceed like above starting from "If it's a hang".