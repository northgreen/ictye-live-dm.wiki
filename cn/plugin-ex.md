# 上手开发一个后端插件

___注意:初期的api可能随时更改，我会听取所有的合理的意见来保证我的软件功能完善___

首先插件加载器会检查你是否定义了Plugin_Main类，这个是插件接入这个系统的入口，使用`from depends import plugin_main`来导入它，并且使用`class Plugin_Main(plugin_main.Plugin_Main):`定义入口

接下来呢，你需要初始化你的插件，请使用`self.plugin_init`来初始化，它的返回值将会作为判断插件类型的依据，具体来讲,返回`"message"`的话插件系统就会认为你的插件能够作为消息的提供器，那就称作为`消息插件`好了，如果返回`analyzer`，这个插件将会作为分析或者过滤上游消息的插件，叫它`分析器`好了

好的，这里反复提到的消息，其实是一个对象，具体看[消息对象](./message-object.md)

另外，插件被成功本系统注册后，将会运行`async def plugin_main(self):`，可以看作是你的程序的主函数，你应确保实现了它并且不会发送意外退出，因为一旦它退出运行，这个插件将会被视为运行结束而被注销

## 消息插件

消息插件需要实现`dm_iter`方法(`def dm_iter(self, params,connect_id):`)
，`params`参数将会传入前端参数字典，`connect_id`是连接id，返回一个可以异步迭代的对象，所有消息将会从这个对象中迭代。

注意，暂时的情况，在每个获取循环中都会调用这个方法，可能你需要根据`connect_id`来判断是否是每次调用都是来源于同一个连接，我暂时没用想好用什么方案来解决它，希望有人能给我提出意见。

## 分析器

对于分析器来言，所有的消息通过`async def message_filter(self, message):`来转换，通过`async def message_anaylazer(self,message):`来获取消息进行分析，注意，这个方法只能获取过滤后的消息。其中的message参数都是消息对象

## 其他的一些功能

### cgi

允许你通过这个向前端提供自定义界面或者资源。

首先你需要将`self.sprit_cgi_support`设置为True，然后设置`plugin_interface.sprit_cgi_path`为插件路径（uri）或者说是个应用名字？定义`sprit_cgi(self, request)`,然后访问`/cgi/{name}`，并且在就能运行它了

这个函数唯一一个参数（self除外）——request其实就是一个`aiohttp.web.Request`对象，对于返回值来说你需要返回一个`web.Response`或者合理的aiohttp的处理函数的应有的返回其实就可以的

### 插件js

首先把`self.plugin_js_sprit_support: bool`设置位`True`然后`self.plugin_js_sprit: str`就会自动被当作前端js插件加载
