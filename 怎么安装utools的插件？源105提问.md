utools 开源插件（github 上搜 utools 能搜到的一些utools插件）使用方法：
第一步需要把 utools 插件修改为自己的插件：

    1. git clone xxxx
    2. 修改 plugin.json 为 package.json
    3. 检测 package.json 内容，需满足一下要求：
```
{
  "name": "rubick-ui-plugin-demo",
  "pluginName": "插件demo",
  "description": "rubick ui 插件demo",
  "author": "muwoo",
  "main": "index.html",
  "logo": "https://www.img/demo.png",
  "version": "0.0.1",
  "preload":"preload.js",
  "homePage": "https://gitee.com/rubick-center/rubick-ui-plugin-demo/raw/master/README.md",
  "pluginType": "ui",
  "features": [
    {
      "code": "index",
      "explain": "测试插件",
      "cmds":[
        "demo",
        "测试"
      ]
    }
  ]
}
```

这样就把这个开源插件改成了你自己的，自己的插件如何安装到rubick，就可以直接根据 rubick 文档来了：https://rubickcenter.github.io/rubick/dev/#%E5%BC%80%E5%8F%91-ui-%E6%8F%92%E4%BB%B6

如果需要发布自己的插件到 rubick 公共插件库，可以参考这个文档：https://rubickcenter.github.io/rubick/dev/#%E5%8F%91%E5%B8%83%E6%8F%92%E4%BB%B6