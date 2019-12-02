Installation procedure of mangamanager.

## Prerequisites
* Linux/Unix environment
* Lua 5.3
* Luarocks

## Dependencies
### Lua modules
* [kikito/md5](https://github.com/kikito/md5.lua)
* luafilesystem

### Tools
* (Optional) [luapp](https://github.com/ryu-raptor/luapp) for generating a standalone lua app.

## Procedure
### Install modules
```
$ cd [your temporally working directory]
$ luarocks --local install luafilesystem
$ git clone https://github.com/kikito/md5.lua
$ cd md5.lua/rockspecs
$ luarocks --local install ./md5-1.1-0.rockspec
```

### Install mangamanager

1. Clone a repository.

```
$ cd [your installation directory]
$ git clone https://github.com/ryu-raptor/mangamanager
$ git clone https://github.com/ryu-raptor/luapp
```

2. Generate bootstrap script

On the directory above.
```
$ cd luapp
$ ./genluapp.sh ../mangamanager manga
```

3. Install mangamanager

Now following directory hierarchy.
```
.
|- luapp
| |- genluapp.sh
| |- etc...
|
|- mangamanager
| |- app.sh
| |- mangamanager (=> symlink to app.sh)
| |- manga.lua
| |- etc...
|
``` 
Move `mangamanager` to local bin directory and rename it `manga`.
```
$ mv mangamanager [local bin directory]/manga
```

4. Testing

Check whether app works.
```
$ cd mangamanager/test
$ manga list
基本情報
管理されている Release ページ
1
2
```

Installation done.