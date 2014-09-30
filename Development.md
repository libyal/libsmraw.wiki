# Python development

## Get version
```
import pysmraw

pysmraw.get_version()
```

## Open handle
```
import pysmraw

smraw_handle = pysmraw.handle()

smraw_handle.open("image.raw")

smraw_handle.close()
```

**Note that the explicit call to close is not required.**

## Open handle using a file-like object
```
import pysmraw

file_object = open("image.raw", "rb")

smraw_handle = pysmraw.handle()

smraw_handle.open_file_object(file_object)

smraw_handle.close()
```

**Note that the explicit call to close is not required.**

## Also see
```
import pysmraw

help(pysmraw)
help(pysmraw.handle)
```

