这里主要说一下nginx的proxy_redirect和其相关的http Location header。


proxy_redirect可用于http、server和location中，语法为```proxy_redirect redirect replacement ```。

proxy_redirect可以修改上游服务器返回的http响应头中的“Location”和“Refresh”字段，比如上游服务器返回了```Location: http://localhost:8080/two/some/uri/```.下面这个指令```proxy_redirect http://location:8080/two/ http://fontend/one/;```会把这个字段改为```Location: http://frontend/one/some/uri/```.

如果replacement里面没有服务器的名字，那么nginx默认的主server的名字和端口会被插入。

默认的default参数使用了‘location’和proxy_pass指令中的参数。因此下面两个配置是等价的:
```
location /one/ {
    proxy_pass http://upstream:port/two/;
    proxy_redirect default;
}

location /one/ {
    proxy_pass http://upstream:port/two/;
    proxy_redirect http://upstream:prot/two/ /one/;
}
```

这个指令中也可以使用正则表达式。

下面的配置可以把上游服务器的scheme修改为和主server一样的设置：
```
location /one/ {
    proxy_pass http://upstream:port/two/;
    proxy_redirect http:// $scheme://;
}
```

接下来看一下http Location的定义。
The Location response-header field is used to redirect the recipient to a location other than the Request-URI for completion of the request or identification of a new resource. For 201 (Created) responses, the Location is that of the new resource which was created by the request. For 3xx responses, the location SHOULD indicate the server's preferred URI for automatic redirection to the resource. The field value consists of a single absolute URI.
     Location       = "Location" ":" absoluteURI

这个Http header是为了把请求者重定向到一个新的url或者是为了识别一个新的资源。对于状态码为201的响应，这个header指明了新的资源的地址。对于3XX的响应，这个header说的是重定向的地址。

对于Refresh header，可参考<a href="https://en.wikipedia.org/wiki/Meta_refresh">这个wiki</a>