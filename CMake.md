## How to build
You will want to do your builds in the cmake-build folder.

Specify various options with the -D flag (example below)

```
cmake .. -DOPTION1=0 -DOPTION2=1
```

After this, simply do a `make -jXXX` where XXX is the number of threads you wish to build with.

## Options

See [this](https://github.com/SwagSoftware/Kisak-Strike/blob/master/kisak-strike-build-options.cmake) file for up to date various options.

