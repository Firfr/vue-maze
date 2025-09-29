<p align="center">
    <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/license-MIT-blue" alt="license MIT"></a>
    <a href="https://qm.qq.com/q/iifNs5qukg"><img src="https://img.shields.io/badge/QQ%E7%BE%A4-920930589-green" alt="QQ群：920930589"></a>
</p>

## 镜像制作

- 原项目地址
  - 官网 https://maze.wenzi.games/
  - GitHub仓库 https://github.com/setube/vue-maze
- 我汉化和构建docker镜像的仓库
  - GitHub仓库 https://github.com/Firfr/vue-maze
  - Gitee仓库 https://gitee.com/firfe/vue-maze


如果镜像拉取失败，请B站发私信，或提issues，华为云上的镜像仓库默认推送的镜像不是公开的，有可能是我忘记设置公开了。

当前制作镜像版本(或截止更新日期)：0.0.6 2025年09月29日

原项目没有docker镜像，我制作了docker镜像，最终镜像只有1M左右。

具体汉化了那些内容，请参考[翻译说明](./翻译说明.md)。

只做了汉化和简单修改，有问题，请到原作者仓库处反馈。

欢迎关注我B站账号 [秦曱凧](https://space.bilibili.com/17547201) (读作 qín yuē zhēng)  

有需要帮忙部署这个项目的朋友,一杯奶茶,即可程远程帮你部署，需要可联系。  
微信号 `E-0_0-`  
闲鱼搜索用户 `明月人间`  
或者邮箱 `firfe163@163.com`  
如果这个项目有帮到你。欢迎start。

### 镜像

从阿里云或华为云镜像仓库拉取镜像，注意填写镜像标签，镜像仓库中没有`latest`标签

容器内部端口`5153`，可通过设置启动参数的值来指定监听端口。

- AMD64镜像
  ```bash
  swr.cn-north-4.myhuaweicloud.com/firfe/vue-maze:0.0.6
  ```
- ARM64镜像
  ```bash
  swr.cn-north-4.myhuaweicloud.com/firfe/vue-maze:0.0.6-arm64
  ```

### docker run 命令部署

```bash
docker run -d \
--name vue-maze \
--network bridge \
--restart always \
--log-opt max-size=1m \
--log-opt max-file=1 \
-p 5153:5153 \
swr.cn-north-4.myhuaweicloud.com/firfe/vue-maze:0.0.6
```
在命令最后追加`-p 端口`自定义端口

### compose 文件部署 👍推荐

```yaml
#version: '3'
name: vue-maze
services:
  vue-maze:
    container_name: vue-maze
    image: swr.cn-north-4.myhuaweicloud.com/firfe/vue-maze:0.0.6
    network_mode: bridge
    restart: always
    logging:
      options:
        max-size: 1m
        max-file: '1'
    ports:
      - 5153:5153
    # 指定端口
    # command: ["-p", "自定义端口"] 
```

### 效果截图

![效果图](图片/效果图.png)


## 迷宫生成器

- 项目框架 [Vue.js](https://cn.vuejs.org)
- 项目UI [Arco Design](https://arco.design/vue)
- 状态管理库 [Pinia](https://pinia.vuejs.org/zh)

# 安装依赖

`npm install`

# 编译项目

`npm run build`

# 运行编译前的项目

`npm run dev`

# 运行编译后的项目

`npm run preview`

## 免责声明

迷宫生成器程序是免费开源的产品，仅用于学习交流使用！       
不可用于任何违反`中华人民共和国(含台湾省)`或`使用者所在地区`法律法规的用途。      
因为作者即本人仅完成代码的开发和开源活动`(开源即任何人都可以下载使用)`，从未参与用户的任何运营和盈利活动。    
且不知晓用户后续将`程序源代码`用于何种用途，故用户使用过程中所带来的任何法律责任即由用户自己承担。      

## License

迷宫生成器 vue-maze Inc [MIT license](https://opensource.org/licenses/MIT).