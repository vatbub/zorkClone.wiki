This application uses the FOKLogger, which is a nice wrapper around `java.util.logging` implemented in the [common Library](https://github.com/vatbub/common/). The logs are saved in the application folder. The exact location of that folder depends on your OS:
- On Windwos, this is `%AppData%\zork\logs` or `%AppData%\zorkGameEditor\logs`
- On Mac, this is `$HOME/Library/Application Support/zork/logs` or `$HOME/Library/Application Support/zorkGameEditor/logs`
- On Linux, this is `$HOME/.local/share/zork/logs` or `$HOME/.local/share/zorkGameEditor/logs`

In that folder, you will find a log file for each session, that is that at every launch of zork, a new log file is created. If we asked you to send us the logs, please try to locate the logs that were created while your issue occurred, but if you are in doubt, more logs are better :)

If you wish to see what is in the logs, you can use any ordinary text editor to view them (like [Notepad++](https://notepad-plus-plus.org/)), they are simple `xml` files. If you wish a more _human friendly_ representation, you can download the [OtrosLogViewer](https://github.com/otros-systems/otroslogviewer#otroslogviewer).