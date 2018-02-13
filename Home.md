Welcome to the skytime wiki!


***


# skytime支持特性

支持Windows/Linux平台，最小化单机系统设计

支持dashboard可视化监控网内在线长连接状态及消息推送统计

支持长连接10W+(windows虚拟机8 core, 32G memory)

基于consistent hash按房间(缺省10个房间)散列终端长连接

支持网内终端全网广播

支持按房间号向网内终端推送消息(本质上是发布者/订阅者模型 publisher/subscriber, 类似于订阅各个频道)

支持单点(按终端mid, 一个或多个mid)定向推送消息

加入ACK超时重传功能

支持IP LIMIT

支持graceful shutdown

支持telnet

TO DO LIST :

支持级联，提取下级网内终端在线状态监控统计

根据当前广播流量大小，做相应的traffic_limit限制

支持基于TLS 数据传输支持TLS  wss://example.com:8080/wss

支持接入etcd/zookeeper

# skytime配置文件config.ini

product=skytime

listen_addr=:8000

max_room_limit=10

max_conn_limit=100000

max_ping_interval=-1

enable_web_console=1

enable_ack_rto=1

enable_graceful=1

enable_verbose_log=1

max_retry_ttl=8

max_wait_ttl=64

client_ip_limit=127.0.0.1 10.18.240.0/24 10.18.31.0/24 10.186.112.39

console_ip_limit=127.0.0.1 10.18.31.0/24 10.18.240.0/24

detect_peer_interval=10

app_server_ip=10.18.31.121

配置项说明

配置项	说明	缺省值
product	产品名称	skytime

listen_addr	监听地址即端口	:8000

max_room_limit	最大内部分组限制	100

max_conn_limit	最大链接限制	100000

max_ping_interval	最大保活包间隔周期	54

enable_web_console	启用dashboard	0

enable_ack_rto	启用ack超时重传	1

enable_graceful	启用graceful shutdown	1

enable_verbose_log	启用冗余日志输出	0

max_retry_ttl	最大超时重传时间间隔	8

max_wait_ttl	最大超时重传等待时间	64

client_ip_limit	客户端IP限制列表	0.0.0.0

console_ip_limit	控制台IP限制列表	127.0.0.1

detect_peer_interval	定时探活客户端在线状态	1800

app_server_ip	应用服务器IP	127.0.0.1

# API接口行为定义

长连接服务提供，服务端调用，推送数据
全网广播API(POST方法): /api/broadcast_all
curl -i -d "HELLO" http://127.0.0.1:8000/api/broadcast_all

单点定向API(POST方法): /api/broadcast_peers
curl -i -d "{\"peers\":\"57953659-5D9C-AC4A-DA1E-4C5C72E0CD66\", \"br_msg\": \"asdfasdfasdsdfgsdfhgdfgsddfgsdfg\"}" http://127.0.0.1:8000/api/broadcast_peers

服务端提供，长连接调用，跟新终端状态

客户端下线 127.0.0.1:port/api/client_offline.json 
客户端上线 127.0.0.1:port/api/client_online.json

# 通讯报文

客户端接收到的推送报文或skytime服务端接收到的客户端通知报文格式
服务端到客户端的推送报文 : Server -> Client svr_flag: 1 msg_type: 最多为7种不同报文类型（可能不够用,有必要修正一下，32或64较好一点 ）
服务端主动推送的消息类型[ 000: 广播 001: 定向推给mid列表 011：服务端发送ack报文 100: 刷新mid报文]

数据帧报文

typedef struct {

    本次报文响应序列编号
    unsigned int ack_seq ; 
    版本 当前版本为 1
    unsigned char msg_ver:4;     

ifdef SKT_VER 1.0

    推送消息类型[ 000: 广播  001: 定向推给mid列表  010: 客户端发送的通知报文 100: 刷新mid报文] 
    unsigned char msg_type:3;

    server | client   [ 0: client, 1: server ]
    unsigned char svr_flag:1;    
else

    unsigned char reserved:4     // 保留
   
    推送消息类型[ 000: 广播  001: 定向推给mid列表  010: 客户端发送的通知报文 100: 刷新mid报文] 
    unsigned char msg_type:7;   

    unsigned char svr_flag:1;    // server | client   [ 0: client, 1: server ]
endif

    unsigned int  body_len;      // 正文大小  
     
    char body[];                 // 正文内容


} __attribute__ ((packed)) push_msg_t;


天擎客户端或skytime服务端ACK响应的报文格式

ACK报文

typedef struct {

    unsigned int ack_seq ;          // 客户端响应给服务端的报文序列号

    unsigned char msg_ver:4;        // 版本 当前版本为 1

    unsigned char msg_type:3;       // 应答报文类型 [ 3：应答报文 ]

    unsigned char svr_flag:1;       // server | client   [ 0: client, 1: server ]

} __attribute__ ((packed)) ack_msg_t;

客户端的主动通知报文

客户端到服务端的通知报文 : Client -> Server  svr_flag: 0  msg_type: 最多为7种不同报文类型( 可能不够用,有必要修正一下，32或64较好一点 ）

客户端主动发送的消息类型[ 010: 客户端发送的普通通知报文  100: 客户端发送的mid变更报文      011：客户端发送的ack报文 ]

ACK应答报文 ：Client -> Server 或 Server -> Client


# 性能指标
30W长连接

长接连数量 发送消息次数                客户端收到消息数量   资源占用

30W    每10秒发送一次，           共720次（2H）         （100%成功率）  Cpu < 30%(低) Mem < 9G(低)

Longtest，经过15H的测试，结果如下。

长连接数量 发送消息次数  资源占用
30W             5400《1次/10S》  Cpu < 30%(低) Mem < 9G(低)
应收到161828280 实收到1617682800
成功率99.96%             　

定向客户端推送（带ACK）

长连接数量 发送消息次数  收到消息数 资源占用
3000          每10秒发送一次，共720次（2H）  （100%成功率） Cpu < 20%(低) Mem < 1G(低)