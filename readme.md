# Windows下DNS解析程序nslookup的处理流程

## main函数执行流程

```
1. 初始化状态变量（debug、recurse、type等）
2. 获取系统网络配置（通过 GetNetworkParams）
3. 分配内存后再次获取网络配置
4. 提取DNS服务器地址和域名信息
5. 初始化Winsock库
6. 解析命令行参数并根据结果进入相应模式
7. 清理资源
```

## DNS查询函数流程（PerformLookup）

```
1. 声明变量并对参数进行验证
2. 确定查询类型(A记录/PTR记录)
3. 将域名格式化（域名转QNAME格式，IP转in-addr.arpa格式）
4. 构建DNS查询数据包（Header + Question）并分配内存
5. 发送请求（通过UDP端口53）
6. 解析响应数据（检查RCODE，提取Answer）
7. 输出结果、释放内存
```
