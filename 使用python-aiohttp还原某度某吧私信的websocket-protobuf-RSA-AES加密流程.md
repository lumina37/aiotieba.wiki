本人是一名大三学生，因为某吧吧务管理有自动发送私信的需求，我就利用课余时间逆向研究了某吧app的私信功能。刚准备研究的时候，我在github和吾爱破解都搜了一下，没找到相关内容，这篇文章算是补个漏吧

先给个Unlicense开源仓库地址https://github.com/Starry-OvO/Tieba-Manager还望各位能赏个star

jadx反编译应该算是很常规的逆向手段了，而且说实话我没写过java也不太了解java，只能靠C++的开发经验来推测代码的用途，我这篇文章的参考价值可能更多地在python实现上

如下图，用网页端打开某吧私信页的时候可以明显看到一个status_code=101的websocket建立请求，并且发送和接收私信都是在这个websocket上实现，我就大胆猜测app的私信功能也是基于websocket实现的

<img width="1912" alt="010-网页端websocket" src="https://user-images.githubusercontent.com/48282276/173098204-1ef8eea7-0fcd-400e-af3b-643cad84174a.png">

打开模拟器和wireshark开始抓包。然后打开私信界面

<img width="539" alt="020-app私聊界面" src="https://user-images.githubusercontent.com/48282276/173099765-1202f4c5-aaa3-4e62-8679-de7f3e3c4d8b.png">

wireshark抓到了websocket建立请求，追踪这个请求的TCP流

<img width="753" alt="030-wireshark追踪流" src="https://user-images.githubusercontent.com/48282276/173099798-bb64192e-c985-483e-b1bd-f491f9e5bf3e.png">

如下图所示，可以发现该请求的Host和网页端的一致，都是im.tieba.baidu.com:8000

<img width="1378" alt="040-抓包ws建立请求" src="https://user-images.githubusercontent.com/48282276/173100150-7c37faae-9d71-4a31-a5e6-57da1d342ed4.png">

观察一下client发给server的第一个websocket包，如下图所示。可以看到很多明文的字符串，但也夹杂着一些不能ascii解码的内容，出于直觉我猜测这是protobuf的编码效果

<img width="1707" alt="050-分析ws第1帧" src="https://user-images.githubusercontent.com/48282276/173100175-49c92f59-5607-46b4-a62b-921eac4f2258.png">

再看后续双方通信的websocket包，完全不包含明文，我推测这是某种加密的效果

<img width="1367" alt="051-分析ws第2帧" src="https://user-images.githubusercontent.com/48282276/173100762-65408ae5-33cd-4b24-ba69-81db47802484.png">

<img width="1363" alt="052-分析ws第3帧" src="https://user-images.githubusercontent.com/48282276/173100764-d9e595c1-4b9b-4e25-95b7-ac52274d7d82.png">

jadx反编译某吧极速版app

<img width="384" alt="060-jadx打开极速版" src="https://user-images.githubusercontent.com/48282276/173100770-b79497e5-85b6-49c9-8163-06ab47d8a12e.png">

搜索字符串im.tieba.baidu.com并跳转到下图位置

<img width="762" alt="070-jadx搜索imtieba" src="https://user-images.githubusercontent.com/48282276/173100777-55b1a706-11f1-4ff6-9faa-b999e7049e98.png">

搜索一下该变量被调用的位置，如下图红框所示。蓝框标出的是伏笔，和后续的RSA加密有关

<img width="1070" alt="080-jadx跟踪url" src="https://user-images.githubusercontent.com/48282276/173100786-77041e37-7ed7-49bf-b551-424d2651a4ef.png">

跟踪这个链接，我们可以找到Socket的初始化方法

<img width="996" alt="090-找到socket初始化函数" src="https://user-images.githubusercontent.com/48282276/173102292-0862b5ed-6144-4dc3-9b77-a7e42b9cb1fe.png">

注意到上图红框里的MessageManager，因为它有个类方法sendMessage（如下图），再综合其他一系列特征，比如创建并行化任务队列的相关方法，我判断出这应该是负责收发包的类

<img width="739" alt="100-注意到MessageManager" src="https://user-images.githubusercontent.com/48282276/173102311-ba988981-8ff4-4901-965b-967e18fb8848.png">
<img width="643" alt="120-sendMessage进入发包函数" src="https://user-images.githubusercontent.com/48282276/173102318-a1270ddd-1917-4c36-b91b-7635681f444c.png">
<img width="396" alt="130-分析发包函数" src="https://user-images.githubusercontent.com/48282276/173102327-a79011e5-28b6-4951-b099-df618c98ac04.png">
<img width="436" alt="140-注意cmd的作用" src="https://user-images.githubusercontent.com/48282276/173102336-97e0093a-a42a-49d5-92e1-3bf07edd44c7.png">
<img width="701" alt="150-注意mData的作用" src="https://user-images.githubusercontent.com/48282276/173102347-e82a3cad-ece5-4da1-af7b-250c11bd7f8e.png">
<img width="1030" alt="160-跟踪setData" src="https://user-images.githubusercontent.com/48282276/173107272-87835be6-feff-44b5-b7a5-228dc3374789.png">
<img width="479" alt="180-准备跟踪encode" src="https://user-images.githubusercontent.com/48282276/173107285-c34c9577-8030-42d3-be03-c2f0b69ff2b7.png">
<img width="689" alt="190-回到initSocket" src="https://user-images.githubusercontent.com/48282276/173109464-9a4b3e5a-b663-412b-80a6-fee455a6f822.png">
<img width="858" alt="210-发现protobuf" src="https://user-images.githubusercontent.com/48282276/173109473-804f43c6-7949-41d0-85d3-76d0524bfa3d.png">
<img width="1321" alt="220-找到UpdateClientInfoReqIdl字段定义" src="https://user-images.githubusercontent.com/48282276/173109479-e7c74a44-045a-4ee0-be1b-743034a397ce.png">
<img width="579" alt="230-找到UpdateClientInfoReqIdl字段定义" src="https://user-images.githubusercontent.com/48282276/173109483-5b3819cb-b3e9-4c95-8e97-6c3d4278594f.png">
<img width="1149" alt="250-寻找protobuf数据装填位置" src="https://user-images.githubusercontent.com/48282276/173109508-117dbb22-0a8c-45a3-ad30-33e780a85b40.png">
<img width="1081" alt="260-明确装填方式并寻找上级调用" src="https://user-images.githubusercontent.com/48282276/173109526-0720f401-db63-44b2-8922-4959a92cc023.png">
<img width="1223" alt="270-寻找上级调用" src="https://user-images.githubusercontent.com/48282276/173109531-62621958-1b44-4617-ad41-eaa42909da23.png">
<img width="681" alt="280-找到encodeInBackground" src="https://user-images.githubusercontent.com/48282276/173109538-145a2a02-91e6-4ece-8e37-5d020c9aea0f.png">
<img width="1039" alt="290-找到打包方法" src="https://user-images.githubusercontent.com/48282276/173165063-5bc3c43b-4063-4dfe-bbf0-1bac54accccb.png">
<img width="760" alt="300-分析打包方法-改" src="https://user-images.githubusercontent.com/48282276/173165064-6bb33fa6-11da-4b7f-905a-37f5f542ebed.png">
<img width="526" alt="310-e函数分析" src="https://user-images.githubusercontent.com/48282276/173165065-3ce33912-8d7a-4a7d-9031-acb9f12018a3.png">
<img width="563" alt="320-e函数分析gzip" src="https://user-images.githubusercontent.com/48282276/173165067-cdfe3fd0-4531-43f2-9636-27a0c964cb97.png">
<img width="622" alt="330-u a函数分析AES" src="https://user-images.githubusercontent.com/48282276/173165068-bf951058-20c7-499b-97db-e6fdd2b779fd.png">
<img width="326" alt="340-AES密钥" src="https://user-images.githubusercontent.com/48282276/173165070-64c0c7fa-d5a1-4027-aa84-07f15d01afe1.png">
<img width="948" alt="350-寻找g函数被调用的位置" src="https://user-images.githubusercontent.com/48282276/173165071-5cbff80b-9312-4469-be96-a47e2fc39d2a.png">
<img width="714" alt="360-找到g函数被调用的位置" src="https://user-images.githubusercontent.com/48282276/173165089-5c757732-789a-4074-a98b-ed96b14ce83d.png">
<img width="314" alt="370-分析eo" src="https://user-images.githubusercontent.com/48282276/173165093-7421e705-8639-41c5-bb7c-1ea5f780bd44.png">
<img width="488" alt="380-eo随机生成36bytes" src="https://user-images.githubusercontent.com/48282276/173165096-1c90f95f-d0a7-4c15-a0ef-8699f3b6bf96.png">
<img width="622" alt="390-生成AES密钥" src="https://user-images.githubusercontent.com/48282276/173165097-8b9d27ed-bf70-43d3-a000-4d1bb116e3ee.png">
<img width="762" alt="400-阐释上层函数-改" src="https://user-images.githubusercontent.com/48282276/173165103-8e1cfdc8-2932-4105-9bb1-5e74d7dac7e4.png">
<img width="536" alt="400-分析a a函数-改" src="https://user-images.githubusercontent.com/48282276/173165110-8b087267-71af-4d21-9888-70654aef3e61.png">
<img width="746" alt="420-保存字节流" src="https://user-images.githubusercontent.com/48282276/173165122-525f0a4d-34d1-406e-9819-2a7b71c7d2b5.png">
<img width="515" alt="430-分析9字节头部" src="https://user-images.githubusercontent.com/48282276/173165124-45411fe0-ae91-49f9-89b6-d1ee497fc0b9.png">
<img width="734" alt="440-分析protobuf" src="https://user-images.githubusercontent.com/48282276/173165127-3f58e4e6-0ab5-4cb8-a80c-a06dd3ba4496.png">
<img width="1005" alt="450-寻找secretKey的生成方式" src="https://user-images.githubusercontent.com/48282276/173165137-8cf2e791-6a81-45e3-8899-9af2c34c2fe4.png">
<img width="899" alt="460-寻找secretKey的生成方式" src="https://user-images.githubusercontent.com/48282276/173165146-29b84d58-4569-4e1f-a270-7a694471cd2e.png">
<img width="690" alt="470-寻找secretKey的生成方式" src="https://user-images.githubusercontent.com/48282276/173165147-6950295f-0637-4bf4-98bc-1c032e6c8e8f.png">
<img width="313" alt="480-寻找secretKey的生成方式" src="https://user-images.githubusercontent.com/48282276/173165149-5bb616b0-8a92-45b7-b0f0-baf0606835e7.png">
<img width="625" alt="490-RSA生成secretKey" src="https://user-images.githubusercontent.com/48282276/173165152-9c399ab1-a4d7-44fb-86a0-65491d19d537.png">
<img width="529" alt="500-RSA导入公钥" src="https://user-images.githubusercontent.com/48282276/173165153-d96e05a5-2904-414a-892b-e9b74f710539.png">
<img width="1198" alt="510-查找g的调用位置" src="https://user-images.githubusercontent.com/48282276/173165160-d15c46e2-0a9c-4caf-b824-fa1bfb73eb80.png">
<img width="915" alt="520-找到g的调用位置" src="https://user-images.githubusercontent.com/48282276/173165161-1ff87fa0-fd65-46a0-abf3-c9085cc94318.png">
<img width="711" alt="530-找到RSA公钥的来源" src="https://user-images.githubusercontent.com/48282276/173165162-27bbf3ae-1373-4357-9e43-e848cffa2eae.png">
<img width="1373" alt="550-重新分析ws帧" src="https://user-images.githubusercontent.com/48282276/173165165-d33f0b8e-4e83-4bc9-a4a0-06cc8b8db6ed.png">
<img width="763" alt="560-找出私信Message" src="https://user-images.githubusercontent.com/48282276/173165166-c17df56f-f200-4b29-b78d-3fef0320a1f9.png">
<img width="540" alt="570-找出私信protobuf" src="https://user-images.githubusercontent.com/48282276/173165167-b6dfb8c1-106a-4daa-8b2b-5a91c5209c16.png">
<img width="346" alt="580-找出私信protobuf" src="https://user-images.githubusercontent.com/48282276/173165169-fa7d517e-0e9e-4672-9432-93c6217362d8.png">
<img width="243" alt="590-编写客户端信息上报protobuf" src="https://user-images.githubusercontent.com/48282276/173165171-eb93ad50-f2b4-4b78-b0d9-c891c4d1a8e2.png">
<img width="268" alt="595-编写私信protobuf" src="https://user-images.githubusercontent.com/48282276/173165172-5691ce2a-5118-4f0f-ac86-f315842a72bb.png">
<img width="361" alt="600-分析websocket解包函数" src="https://user-images.githubusercontent.com/48282276/173165177-83e1105b-5a2f-4368-a03d-83841ef41d77.png">
<img width="275" alt="610-编写客户端信息上报返回protobuf" src="https://user-images.githubusercontent.com/48282276/173165178-9663fe37-36ad-4349-b70a-d5a60355ac78.png">
<img width="308" alt="615-编写私信返回protobuf" src="https://user-images.githubusercontent.com/48282276/173165180-1e52a57c-d3c9-48bd-bd22-160dc868b5c4.png">
<img width="1275" alt="800-私信测试" src="https://user-images.githubusercontent.com/48282276/173165181-d629ae2f-e20c-4c58-8499-e86e9399d4e1.png">
![810-私信测试](https://user-images.githubusercontent.com/48282276/173165183-61eefeee-7c7b-4549-ba51-52b5321664cc.jpg)
<img width="673" alt="820-编写websocket打包函数" src="https://user-images.githubusercontent.com/48282276/173165185-faddce86-5861-48c3-bfe9-80cb2e3bedcc.png">
<img width="497" alt="830-编写websocket解包函数" src="https://user-images.githubusercontent.com/48282276/173165187-8a683b6c-a4b0-462f-9087-85412e17ed11.png">
<img width="575" alt="840-编写AES加密器和密码" src="https://user-images.githubusercontent.com/48282276/173165188-d286873c-c505-4639-9464-a266270ab482.png">
<img width="699" alt="850-编写WebsocketResponse类" src="https://user-images.githubusercontent.com/48282276/173165191-c90c8a3f-d134-48c3-b46d-21be4ac5d105.png">
<img width="494" alt="855-编写WebsocketResponse类的read方法" src="https://user-images.githubusercontent.com/48282276/173165194-39987d9d-cd62-4a1a-9f73-39ddf6341c9f.png">
<img width="464" alt="860-编写ClientSession" src="https://user-images.githubusercontent.com/48282276/173165196-d19a5a33-8800-4dba-9b61-d21470e5e416.png">
<img width="520" alt="865-编写websocket分派器" src="https://user-images.githubusercontent.com/48282276/173165197-6abc7c1f-a738-499d-b357-18ac1626c42c.png">
<img width="628" alt="870-连接websocket" src="https://user-images.githubusercontent.com/48282276/173165201-097399c4-90da-44b9-a871-ada1e66d8a44.png">
<img width="1527" alt="880-发送初始化信息" src="https://user-images.githubusercontent.com/48282276/173165202-425b295c-b36c-40ff-84db-22875cd9a87f.png">
<img width="581" alt="890-发送私信" src="https://user-images.githubusercontent.com/48282276/173165204-4389cbec-34ca-43f8-a0c2-506d6707338d.png">

