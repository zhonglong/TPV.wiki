### 六月二十六日

WebRTC的demo程序 AppRTCMobile，需要美国专线才能使用，分析其原因是 requestTurnServers 函数连接到Google网站获取STUN和TURN服务器地址列表。

改为预置一些STUN服务器列表，

      private List<PeerConnection.IceServer> requestTurnServersTpv(String url)
              throws IOException, JSONException {
        List<PeerConnection.IceServer> turnServers = new ArrayList<>();
        String[] turnUrls = new String[] {"stun:47.92.50.137", "stun:stun.freeswitch.org"};
        String username = "";
        String credential = "";
        for (int j = 0; j < turnUrls.length; j++) {
          String turnUrl = turnUrls[j];
          PeerConnection.IceServer turnServer =
                  PeerConnection.IceServer.builder(turnUrl)
                          .setUsername(username)
                          .setPassword(credential)
                          .createIceServer();
          turnServers.add(turnServer);
        }
        return turnServers;
      }

### 五月十日

根据鼠标事件，构造绘制命令：
imports/ui/components/whiteboard/whiteboard-overlay目录下，
- pencil-draw-listener
- shape-draw-listener
- text-draw-listener

其中所有图形（直线，三角形，矩形，圆形）合在一起处理。

### 四月二十二日

绘制直线，三角形，矩形，椭圆形，自由路径和文本：
imports/ui/components/whiteboard/annotations目录下，
- ellipse
- line
- pencil
- rectangle
- text
- triangle

主要看其中的 getCoordinates 函数取得点坐标，Android端用 drawXXX 方法绘制对应的图形。
从 annotation 取得的坐标是按（100，100）的区域大小，需要根据实际画布宽高做转换。

绘制光标：
imports/ui/components/presentation/cursor目录下，
主要就是画一个半透明的小圆点。

### 四月十一日

    Meteor, the JavaScript App Platform https://www.meteor.com
    https://github.com/meteor/meteor
    2 way communication over DDP with better performance.
    https://github.com/RocketChat/meteor-streamer

BigBlueButton中有两种通信方式，一种是常见的 Mongo.Collection，直接通过集合名称订阅；另一种是 Meteor.Streamer，集合名称为 stream- 拼接流的名字。

Meteor通信细节可以通过Chrome的开发者工具-网络，过滤出 **WS** 类型来查看。可见Meteor底层是按 Distributed Data Protocol(DDP) 协议，基于WebSocket的通信。

    DDP Specification
    https://github.com/meteor/meteor/blob/devel/packages/ddp/DDP.md

### 四月九日

Meteor订阅流程分两步：
- Meteor.subscribe 方法，订阅指定的Collection，根据订阅成功与否触发SubscribeListener回调，订阅失败原因包括名称错误（404），参数错误（400）
- Meteor.addCallback 方法，订阅成功后，数据有更新会触发MeteorCallback回调，包括增删改

Meteor通过 Meteor.getDatabase().getCollection 方法获取数据集合，同时支持where字句来查询，find/findOne来限定结果数量。

### 四月三日

    Meteor's Distributed Data Protocol (DDP) for clients on Android
    https://github.com/delight-im/Android-DDP

程序主体框架基于 Android-DDP，
白板功能位于 whiteboard 目录，监听数据库的 Annotations 集合。