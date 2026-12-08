# 图片 URL 浏览器解析失败排查

## 现象

在“题目事实”中上传图片后，事实内容已经保存了 OSS URL，但图片预览显示“加载失败”。

![题目事实中的图片加载失败](附件/图片URL浏览器加载失败.png)

典型返回地址如下：

```text
http://qal-dufu.oss.corp.qunar.com/qal_dufu_0001/xxx.png
```

此时上传本身可能已经成功，失败发生在浏览器根据返回 URL 加载图片的阶段。

## 原因

### 1. HTTPS 页面拒绝加载 HTTP 图片

训练平台页面使用 HTTPS，而 OSS 返回的是 HTTP 图片地址。浏览器会把这种请求判定为 Mixed Content，并阻止图片加载。

这是浏览器的安全策略，不是前端 `<img>` 标签解析错误，也不适合通过关闭浏览器安全策略长期解决。

### 2. 不能简单把 HTTP 字符串替换成 HTTPS

旧 OSS 内网域名主要用于服务端上传。直接改成：

```text
https://qal-dufu.oss.corp.qunar.com/...
```

仍可能失败，因为该域名的 HTTPS 证书与访问域名不匹配，浏览器会拒绝建立安全连接。

因此，问题不是缺少一个 `s`，而是上传 endpoint 和浏览器访问域名承担了不同职责。

## 解决方案

### 1. 上传地址和浏览器访问地址分开配置

服务端继续使用与 OSS 账号配套的内网 endpoint 上传：

```properties
oss.endpoint=http://qal-dufu.oss.corp.qunar.com
```

新增证书正确、浏览器可以访问的 HTTPS 基础地址：

```properties
oss.public-base-url=https://qimgs.qunarzz.com
```

### 2. 上传成功后转换返回 URL

后端上传仍走 `oss.endpoint`，上传成功后只替换 URL 的 origin：

```text
http://qal-dufu.oss.corp.qunar.com/qal_dufu_0001/xxx.png
                              ↓
https://qimgs.qunarzz.com/qal_dufu_0001/xxx.png
```

对象 path、query 和 fragment 必须保持不变。数据库和前端最终拿到的应是 `https://qimgs.qunarzz.com/...`。

### 3. 不建议修改浏览器安全策略

本地临时关闭 Mixed Content 或证书校验，只能掩盖问题：

- 其他用户的浏览器仍会失败；
- 测试环境和生产环境无法依赖个人浏览器设置；
- 证书错误和不安全内容会失去必要保护。

长期方案应始终是由后端返回证书有效的 HTTPS 图片地址。

## 验证方法

1. 上传一张新图片；
2. 确认接口返回 URL 以 `https://qimgs.qunarzz.com/` 开头；
3. 在浏览器新标签页直接打开该 URL，确认无证书告警；
4. 回到题目事实页面，确认图片预览正常；
5. 检查新保存的事实内容，确保没有继续保存旧的 HTTP 内网地址。

## 结论

图片加载失败的根因是返回 URL 不满足浏览器的安全访问要求：HTTP 地址会被 HTTPS 页面拦截，旧内网域名直接改成 HTTPS 又会遇到证书不匹配。正确处理方式是保留内网 endpoint 负责上传，另配 `oss.public-base-url`，由后端返回可供浏览器访问的 HTTPS URL。
