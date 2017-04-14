Welcome to the Pulltorefresh_Swift wiki!

基本的接口用的是链式，所以可以直接连续的用“.”语法, config属于可选值。在这里面可以进行配置具体样式，demo中都是在cell数目大于40条后设置上拉只提示，不加载，模拟数据已请求完成
### 默认的视图：
`p = PullToRefreshControl(scrollView: tableView).addDefaultHeader(config: { (header) in`
            `header.titleLabel.textColor = UIColor.red`
        `}).addDefaultFooter()`

![](https://github.com/yqwanwu/Pulltorefresh_Swift/blob/master/Pulltorefresh_Swift/default.gif)