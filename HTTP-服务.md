# 一、常见网络传输协议

## 1、HTTP 、HTTPS 超文本传输协议
- 即超文本传输协议，网站是基于HTTP协议，例如网站的图片、css、Js等都是基于HTTTP协议进行传输的。
- HTTTP协议是由 从客户机到服务器的请求（Request）和 从服务器到客户机的响应（Response）进行了约束和规范。
- 即HTTTP协议主要由 请求 和 响应 构成。
- 常用的请求方式 post、get、put、delete

### 请求/请求报文
- 请求由客户端发起，其规范格式为：请求行、请求头、请求主体
- （1）请求行：由请求方式、请求URL和协议版本构成。

- （2）请求头：
   - Host——localhost请求的主机。
   - Cache-Control：max-age=0控制缓存。
   - Accept：*/*接受的文档MIME类型。
   - User-Agent：很重要。
   - Refer：从哪个URL跳转过来的。
   - Accept-Encoding：可接受的压缩格式。

- （3）请求主体：传递给服务端的数据。
   - get请求无请求主体，post有（form data） 
   - 当以post形式提交表单时，请求头里会设置。Content-Type:application/x-www-form-urlencoded。以get方式不需要。

### 响应/响应报文
- 响应由服务器发出，格式为状态行、响应头、响应主体。

## 2、FTP 协议

## 3、SMTP 简单邮件传输协议