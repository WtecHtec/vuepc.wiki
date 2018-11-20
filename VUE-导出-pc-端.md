[celectron 文档](https://electronjs.org/docs)
### 初始化

npm install

### 网页运行项目

npm start

### 导入 electron （如果有可不用）

npm install electron --save-dev

npm install electron-packager --save-dev  （其中electron-packager是打成exe文件的插件。）

### 打包
执行npm run build 生成dist目录

### 运行 pc
执行npm run electron_dev 启动electron

### 生成 pc

npm run electron_build

### pc exe 信息 可修改

# 项目的package.json中
electron-packager <sourcedir> <appname> –platform=<platform> –arch=<arch> [optional flags…]

sourcedir: 资源(dist/package.json)路径，在本例中既是./dist/
appname:打包出的exe名称,这里取名为helloworld
platform :平台名称（windows是win32）
arch: 版本，本例为x64


