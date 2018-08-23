# LUA FFI pass LPCTSTR

``` LUA
function __toChar(text)
    local result = ffi.new("char[?]", #text)
    ffi.copy(result, text)
    return result;
end
```