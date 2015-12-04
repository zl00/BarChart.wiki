Welcome to the BarChart wiki!
直方图动画
上一个GIF来看看效果：

【动画分解】：
1.横纵坐标动画。在加载该页面时，坐标从左方进入，该页面被切换掉时，坐标由右向左左退出。
2.表示数据的直方图从下往上出现，消失时相反方向退出。
3.手势1:点击直方图时，会出现一条由浅入深的光柱，松开时，光柱消失。光柱出现时，标识该条直方柱数据的label弹跳出来。
4.手势2:左右滑动直方图，会相应切换到上一组或者下一组数据。呵呵hd
碎碎念：
有了以上分析，我抽象出goin comeout两个方法，分别用于切换到该页面ui元素的进入动画和该页面切换掉时的ui元素的离开动画。
【技术】：
1.uiview animation。这个是类方法，注意两点：动画可以放在其中之行，它还有个completion block，可以将元素的最终形态写在该block中。
2.界面主要是直方柱和和最大值齐高的光柱组成。光柱主要是用了iOS的渐变色。




【
- (void)drawRect:(CGRect)rect
{
    CGContextRef context = UIGraphicsGetCurrentContext();
    [[UIColor clearColor] set];
    CGContextFillRect(context, rect);
    
    CGColorSpaceRef colorSpace = CGColorSpaceCreateDeviceRGB();
    CGFloat locations[] = { 0.0, 1.0 };
    
    NSArray *colors = nil;
    
    if (self.bgColor != nil)
    {
        colors = @[(__bridge id)[self.bgColor colorWithAlphaComponent:kZLLightMaxAlphaValue].CGColor, (__bridge id)[self.bgColor colorWithAlphaComponent:kLLLightMinAlphaValue].CGColor];
    }
    else
    {
        colors = @[(__bridge id)ZLBarChartViewSelectedColor.CGColor, (__bridge id)[ZLBarChartViewSelectedColor colorWithAlphaComponent:0.0].CGColor];
    }
    
    CGGradientRef gradient = CGGradientCreateWithColors(colorSpace, (__bridge CFArrayRef) colors, locations);
    
    CGPoint startPoint = CGPointMake(CGRectGetMidX(rect), CGRectGetMaxY(rect));
    CGPoint endPoint = CGPointMake(CGRectGetMidX(rect), CGRectGetMinY(rect));
    
    CGContextSaveGState(context);
    {
        CGContextAddRect(context, rect); 当地的点点滴滴
        CGContextClip(context);
        CGContextDrawLinearGradient(context, gradient, startPoint, endPoint, 0);
    }
    CGContextRestoreGState(context);
    
    CGGradientRelease(gradient);
    CGColorSpaceRelease(colorSpace);
}
】
3.要设置整个view 的[self.clipsToBounds = YES;]，否则，客户会看到直方柱从view的下方出现，就恨奇怪了。
4.label弹跳。用了POP框架，主要是：y轴上的移动动画，和alpha值变化动画。
【trick】：
1.手势tap，这个在view的hidden设置为yes或者alpha设置为0或很小数字时不起作用。光柱的特性时，没有点击其上时是客户看不见的状态。但并不意味着你需要设置alpha为0，因为这样你就捕捉不到手势了。你可以取个巧劲，将alpha设置成人眼看不到，但是系统还是承认它有交互的数值。我设置成【0.02】


