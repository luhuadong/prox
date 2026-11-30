# 手动检查指定代理

用 `prox check --proxy` 直接检查某个 HTTP 代理。这次检查不会修改配置文件，也不会改当前 Shell 的环境变量。

```bash
prox check --proxy http://192.168.30.211:7890
```

地址必须是不带认证信息的 `http://` URL。

## 检查做了什么

`prox check` 按顺序执行三步。前一步失败时，后面的步骤不再执行。

| 步骤 | 做什么 | 默认条件 |
| --- | --- | --- |
| Config | 校验这次使用的代理地址 | 不带认证的 `http://` URL |
| Endpoint | 对 `主机:端口` 建立 TCP 连接，连上后立即关闭 | 超时 `connect_timeout`，默认 `2s` |
| Internet | 经该代理 `GET` 检查地址 | 默认 `https://www.google.com/generate_204`，期望 HTTP `204`，超时 `request_timeout`，默认 `8s` |

健康时输出类似：

```text
Proxy: http://192.168.30.211:7890

PASS  Config      valid
PASS  Endpoint    192.168.30.211:7890 reachable  <1 ms
PASS  Internet    www.google.com returned HTTP 204  347 ms

Proxy is healthy.
```

退出状态：

| 退出码 | 含义 |
| --- | --- |
| `0` | 代理健康；若加了 `--local`，表示端口可达 |
| `1` | 端口不可达，或端口可达但测试请求失败 |
| `2` | 命令用法或代理地址非法 |

## 可选参数

只测端口、不访问外网：

```bash
prox check --proxy http://192.168.30.211:7890 --local
```

改用其他检查地址。此时接受 HTTP 200–399，不再要求 204：

```bash
prox check --proxy http://192.168.30.211:7890 --url https://github.com
```

脚本里只要退出码：

```bash
prox check --proxy http://192.168.30.211:7890 --quiet
```

`--local` 与 `--url` 不能同时使用。

## 端口失败时再看主机

Endpoint 为 `connection refused` 时，说明对端有响应，但该端口没有接受连接。可以再确认主机是否在线：

```bash
ping -c 2 -W 1 192.168.30.15
```

- ping 通，且端口 `Connection refused`：主机在线，该端口上没有代理在监听。
- ping 不通，或 TCP 一直超时：先查路由、防火墙和主机是否开机，再查代理进程。

## 实测记录

2026-11-30 检查结果：

| 代理 | 结果 | 说明 |
| --- | --- | --- |
| `http://192.168.30.15:7890` | 不可用，退出码 `1` | Endpoint 失败：`connection refused`，耗时 `<1 ms`。Internet 未执行。ping 两包均通，约 `0.3 ms`。主机在线，端口上没有服务。 |
| `http://192.168.30.211:7890` | 健康，退出码 `0` | Endpoint `<1 ms`。Internet 返回 HTTP 204，耗时 `347 ms`。 |
