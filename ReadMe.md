# getProxy

Get Free Proxy IP and Port

## Description

Allows getting address and port of free proxy servers from two services:
- <https://gimmeproxy.com/docs>
- <https://getproxylist.com/>

It's easy to redirect your Internet connection through a proxy server.

## Installation

```r
install.packages("getProxy")
```

## Usage

```r
library(getProxy)

# Get a proxy from GimmeProxy
proxy <- get_proxy()

# Get a proxy from GetProxyList
proxy <- get_proxy(source = "getproxylist")

# Use the proxy
print(proxy)
```

## Functions

- `get_proxy()` - Get a free proxy IP and port
- `GPfun()` - Internal function

## License

GPL-2

## Author

Alexey Seleznev <selesnow@gmail.com>

## Bug Reports

<https://github.com/selesnow/getProxy/issues>