QuickBeat provides multiple methods to control the app from other processes or across network devices. These methods are:
| Methods  | Control | Availability | Description | Help Page | Read/Write |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| SMTC | Player, Playlist | All Time | ![image](https://github.com/AnesHamdani08/QuickBeat/assets/38377619/b329f84b-064b-47d5-8143-4a60e2605570) | x | R/W |
| Hotkeys | Defined By User | All Time | https://learn.microsoft.com/en-us/windows/win32/inputdev/wm-hotkey | x | W |
| Command Line Arguments | Playlist | At Startup | https://learn.microsoft.com/en-us/windows/win32/intl/command-line-arguments | x | W |
| Jumplist | Playlist | All time even when closed | ![image](https://github.com/AnesHamdani08/QuickBeat/assets/38377619/17cc721b-bc54-4b5c-a971-1e39987ea9d1) | Must set the app as the default player | W |
| Named Pipe [File Pipe] | Playlist | All Time | https://learn.microsoft.com/en-us/windows/win32/ipc/named-pipes | x | W |
| Named Pipe [API] | Player, Playlist | All Time | https://learn.microsoft.com/en-us/windows/win32/ipc/named-pipes | x | R/W |
| Web API | Player, Playlist, QuickLink | 64 Endpoints available | x | R/W |
| QuickLink | Player, Playlist, Messaging, Raw Audio Data | Manually Enabled | Custom Protocol To Control and Be Controlled By the App | https://github.com/AnesHamdani08/QuickBeat/wiki/QuickLink | R/W |
| Aqua | Full app control | All Time | Reserved for in app use only | x | R/W |

_Help pages are under construction and will be updated soon_

