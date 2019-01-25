# Integration with webservers and with databases

1. It's expected that the database and the application share the same timezone and locale
   * see [#120](https://github.com/urweb/urweb/issues/120), [#163](https://github.com/urweb/urweb/issues/163)
2. If you run Ur/Web behind Nginx, then it usee the option `merge_slashes off`
   * [thread](http://www.impredicative.com/pipermail/ur/2019-January/002829.html)
