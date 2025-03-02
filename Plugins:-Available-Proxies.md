| Proxy  | Control | Coverage | Description | Permissions |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| PlayerProxy | R/W | 76% | Controls functionality of the core `Player` class | Stream Handle,Stream Metadata,Load Media,Playback,Seek,Volume,FX,VFX,Total Control |
| PlaylistProxy | R/W | 86% | Controls functionality of the `Playlist` class attached to the current player | Read,Update,Add,Remove,Reorder,Index,Clear,Total Control |
| LibraryProxy | R/W | 67% | Controls functionality of the core `Library` class | Search,Read,Add,Update,Delete,Clear,Total Control |
| MetadataReference | R/W | 100% | Controls functionality of the core `Metadata` class | Read |
| MetadataGroupReference | R/W | 100% | Controls functionality of the core `MetadataGroup` class | Read |
| UIProxy | W | Notification Only | Controls aspects of the UI | Push Notification |
| IPC | R/W | 100% | Provides a way to communicate between plugins | None |
| Aqua | R/W | 100% | Provides access to the Aqua script engine | Controlled by the Hypervisor |
