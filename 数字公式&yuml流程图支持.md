# 数字公式&yUML流程图支持

Towxml3.0完整地支持`Latex`及`yUML`所有功能。

由于小程序的诸多限制，要完整地支持该功能需要自行架设『渲染服务』。

**详情参见后续步骤。**

## 渲染服务架设

- 服务器需要安装`nodejs 8.0+`
- 克隆`markdown-server`项目到服务器的磁盘
  - `git clone https://github.com/sbfkcel/markdown-server`
- 安装依赖
  - `npm install`或`yarn`
- 运行服务
  - `node index.js`
- 访问服务`http://服务器IP:8001?tex=hello`
  - 如果有显示`Hello`字眼则说明服务部署成功
  - 端口号可打开`index.js`文件自行修改（文件最后一行）
- 将服务地址`http://服务器IP:8001?tex`、`http://服务器IP:8001?yuml`填写到`towxml/config.js`中

## 如何插入Latex公式

## 如何插入yUML流程图



