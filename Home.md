## 此TarsGo与公开版本的差异

1. 去掉代码中`github.com/TarsCloud/TarsGo/`的绝对路径，使内网版本taf和开源版本更统一；
2. 合并内网版本变动，`ParsePackage()`支持自定义协议；

## 新建工程方法

1. 配置GOPATH，比如`export GOPATH=$HOME/go`，导出GOPATH的bin目录`export PATH=$GOPATH/bin:$PATH`
2. 获取tars代码中的server生成脚本：`mkdir -p $GOPATH/src/github.com/tars-go/ && cd $GOPATH/src/github.com/tars-go/ && git clone https://github.com/tars-go/tars.git && ln -s $GOPATH/src/github.com/tars-go/tars/tools/create_tars_server.sh $GOPATH/bin/`
3. 在非GOPATH目录下执行如下脚本，创建Demo程序`$GOPATH/src/github.com/tars-go/tars/tools/create_tars_server.sh DemoGroup DemoProject DemoServant`
4. 编译并运行例子代码：`cd DemoProject/DemoServant/ && ./start.sh`

## 相关资料

1. [Tars新手资料索引](/tars-go/TarsGo/wiki/新手资料索引)