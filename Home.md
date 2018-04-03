## 概述
可滑动展示超出屏幕大小的部分，常用的UITableView、UICollectionView、UITextView、UIWebView都是继承或使用的其原理。

## 属性与方法
// 内容视图的大小,默认为CGSizeZero
* @property(nonatomic) CGSize contentSize;

// 为内容视图周围增加可滚动区域,默认为UIEdgeInsetsZero
* @property(nonatomic) UIEdgeInsets contentInset;

// 内容视图的原点相对于scrollView的原点的偏移量(左上方向偏移为正数),默认为CGPointZero
* @property(nonatomic) CGPoint contentOffset;

// 设置内容视图的原点相对于scrollView的原点的偏移量
* -(void)setContentOffset:(CGPoint)contentOffset animated:(BOOL)animated;

