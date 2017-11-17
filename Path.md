#### Path 添加子图形  

`添加圆`  
drawArc(float left, float top, float right, float bottom, float startAngle, float sweepAngle, boolean useCenter, Paint paint)  
`添加另一个 Path `  
addPath(Path path)  
`弧形或扇形 x, y, radius 这三个参数是圆的基本信息，最后一个参数 dir 是画圆的路径的方向`  
addCircle(float x, float y, float radius, Direction dir)  
`添加椭圆 `  
addOval(float left, float top, float right, float bottom, Direction dir)    
addOval(RectF oval, Direction dir)  
`添加矩形 `  
addRect(float left, float top, float right, float bottom, Direction dir)  
addRect(RectF rect, Direction dir)  
`添加圆角矩形 `  
addRoundRect(RectF rect, float rx, float ry, Direction dir)  
addRoundRect(float left, float top, float right, float bottom, float rx, float ry, Direction dir)  
addRoundRect(RectF rect, float[] radii, Direction dir)  
addRoundRect(float left, float top, float right, float bottom, float[] radii, Direction dir)  

#### Path 画线（直线或曲线）  

lineTo(float x, float y)  绝对坐标  
rLineTo(float x, float y) 画直线  相对坐标  
moveTo(float x, float y) / rMoveTo(float x, float y) 移动到目标位置  
close() 封闭当前子图形  
arcTo(RectF oval, float startAngle, float sweepAngle, boolean forceMoveTo)  
arcTo(float left, float top, float right, float bottom, float startAngle, float sweepAngle, boolean forceMoveTo)  
arcTo(RectF oval, float startAngle, float sweepAngle) 画弧形  
`这个方法和 Canvas.drawArc() 比起来，少了一个参数 useCenter，而多了一个参数 forceMoveTo 。少了 useCenter ，是因为 arcTo() 只用来画弧形而不画扇形，所以不再需要 useCenter 参数；而多出来的这个 forceMoveTo 参数的意思是，绘制是要「抬一下笔移动过去」，还是「直接拖着笔过去」，区别在于是否留下移动的痕迹。`  
addArc(float left, float top, float right, float bottom, float startAngle, float sweepAngle)  
addArc(RectF oval, float startAngle, float sweepAngle) 画弧形  
`又是一个弧形的方法。一个叫 arcTo ，一个叫 addArc()，都是弧形，区别在哪里？其实很简单： addArc() 只是一个直接使用了 forceMoveTo = true 的简化版 arcTo() `  
quadTo(float x1, float y1, float x2, float y2)  
rQuadTo(float dx1, float dy1, float dx2, float dy2) 画二次贝塞尔曲线  
贝塞尔曲线：贝塞尔曲线是几何上的一种曲线。它通过起点、控制点和终点来描述一条曲线，主要用于计算机图形学。概念总是说着容易听着难，总之使用它可以绘制很多圆润又好看的图形，但要把它熟练掌握、灵活使用却是不容易的。  
cubicTo(float x1, float y1, float x2, float y2, float x3, float y3)  
rCubicTo(float x1, float y1, float x2, float y2, float x3, float y3) 画三次贝塞尔曲线  

#### 辅助的设置或计算  

setFillType(Path.FillType ft) 设置填充方式  
WINDING 是「全填充」、EVEN_ODD 是「交叉填充」、INVERSE_EVEN_ODD、INVERSE_WINDING  

