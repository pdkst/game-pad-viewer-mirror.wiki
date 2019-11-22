Welcome to the game-pad-viewer-mirror wiki!

#### 介绍
GamePadViewer镜像，原网使用了大量谷歌的CDN，国内访问极慢，并伴随部分时候无法访问，所以将这个网站进行镜像，本地访问或者使用静态博客页面，达到加速访问的目的。

#### 快速开始
docker:
```
docker pull withnoword/gamepad:latest
docker run -p 80:80 gamepad
```
然后通过`http://localhost/gamepad`即可访问，如果自定义端口请修改端口到自定义的
```
docker pull withnoword/gamepad:latest
docker run -p [自定义端口]:80 gamepad
```
`http://localhost:[自定义端口]/gamepad`