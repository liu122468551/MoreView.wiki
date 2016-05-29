类似支付宝菜单页面
可以只要colcount 列 以及每一列的高度。会自动去布局
     MoreMenuView  * moremenView = [[MoreMenuView alloc]initWithArray:MenuArray colcount:3 height:60];
    moremenView.delegate = self;
    moremenView.frame = CGRectMake(0, 0, ScreenWidth, ScreenHeight-64-49);
    [self.view addSubview:moremenView];
下面是设置效果

