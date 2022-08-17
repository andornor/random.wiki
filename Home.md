# Tools
* [URL Void](http://urlvoid.com/)
* [Regex Tester](http://regexpal.com)
* [Sublime Text Editor](http://www.sublimetext.com)

# Links
* [Source Code Search Engine](https://publicwww.com/)
* [craigslist scanner](https://github.com/wick2o/cl)
* [Zeltser.com](http://zeltser.com)
* [JS Unpacker](http://matthewfl.com/unPacker.html)

# Chromium
Useful parameters
* --proxy-server="socks5://host:port"
* --host-resolver-rules="MAP * ~NOTFOUND , EXCLUDE localhost"
* --user-data-dir=dir [default: ~/.config/chromium/Default] 

# Stupid Mac
Give me my Fn keys!

    echo 2 > /sys/module/hid_apple/parameters/fnmode

# SSH Fun
ssh_config

    Host shortname
        Hostname fqdn
        User username
        IdentityFile id_rsa
        DynamicForward <port>
        LocalForward <port> host:port
        ProxyCommand nc -x proxy_host:proxy_port %h %p

