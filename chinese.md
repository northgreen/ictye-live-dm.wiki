# 欢迎来到ictye live dm Wiki

这个项目旨在为主播提供完整的，高度可自定义的直播间信息流功能，通过各种api，来实现直播间信息流的 整合，分析，处理以及直播间玩法应用的开发

## 开始使用它

1. 部署ictye live dm：你只需要简单的解压它就好，默认情况的启动脚本是为Windows用户提供的，不过在非Windows操作系统上，你仍旧可以使用`requirement.txt`来配置环境并且使用`python -m ictye-live-dm`来启动项目
2. 配置项目：
   1. 这个软件是通过插件的形式来实现弹幕的获取，弹幕的分析和处理
   2. `/plugin`里放置python脚本插件，可以在后端提供弹幕，分析弹幕以及提供前端接口等待
   3. `/web/`里都是前端的资源，其中`/web/api`和`/web/cgi`是一个占位用的文件夹（方便开发。。。。。。。。。），`/web/js/`中是存放的前端的脚本，此外，你可以编辑style内的文件来定义你自己的样式

## 目录

1. [上手开发一个插件](./chinese/plugin-ex.md)
2. [api手册](./chinese/api.md)
3. [消息对象](./chinese/message-object.md)

使用愉快~
