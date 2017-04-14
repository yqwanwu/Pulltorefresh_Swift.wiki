Welcome to the Pulltorefresh_Swift wiki!

基本的接口用的是链式，所以可以直接连续的用“.”语法, config属于可选值。在这里面可以进行配置
### 默认的视图：
`p = PullToRefreshControl(scrollView: tableView).addDefaultHeader(config: { (header) in`
            `header.titleLabel.textColor = UIColor.red`
        `}).addDefaultFooter()`
