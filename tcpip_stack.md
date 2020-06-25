Stack
==================================================


## 属性

* transportProtocols

    ```
    {transport protocol number : &transportProtocolState}
    ```

* networkProtocols

    ```
    {network protocol number: &NetworkProtocol}
    ```

* demux
* stats
* mu (mutex)
* nics

    ```
    {NIC ID: NIC}
    ```

* routeTable, list of Route
* PortManager

## methods

1. SetTransportProtocolHandler
    * 设置 Transport Protocol stack 级别默认 handler
    * 必须初始化的时候设置，不允许运行时设置

2. SetRouteTable
    * 设置 stack 的 route table
    * 配置了 地址 到 NIC 的映射
3. FindRoute
    * 没找到的话新建一条记录
4. CreateNIC
    * 用 NIC ID, link-layer endpoint 创建 NIC
5. AddAddress
    * 根据 NIC ID 找到 NIC 然后把 地址注册到 提供的 protocol

10. NewEndpoint
    * 找到 transport protocol
    * 用 network + queue 新建 endpoint
11. RegisterTransportEndpoint
    * 注册 endpoint

20. Stats
    * 返回 stack 当前的快照
