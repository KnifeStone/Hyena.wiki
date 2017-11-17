`基础知识：绘制的坐标系，左上角的圆点是（0,0） 右下为正，左上为负`

`颜色填充`
drawColor(@ColorInt int color)  
`画圆`  
drawCircle(float centerX, float centerY, float radius, Paint paint)  
`画矩形`  
drawRect(float left, float top, float right, float bottom, Paint paint)   
`画点`  
drawPoint(float x, float y, Paint paint)   
`画点（批量）`  
drawPoints(float[] pts, int offset, int count, Paint paint)  
drawPoints(float[] pts, Paint paint)   
`画椭圆`  
drawOval(float left, float top, float right, float bottom, Paint paint)   
`画线`  
drawLine(float startX, float startY, float stopX, float stopY, Paint paint)   
`画线（批量）`  
drawLines(float[] pts, int offset, int count, Paint paint)  
drawLines(float[] pts, Paint paint)   
`画圆角矩形`  
drawRoundRect(float left, float top, float right, float bottom, float rx, float ry, Paint paint)  
`添加圆`  
drawArc(float left, float top, float right, float bottom, float startAngle, float sweepAngle, boolean useCenter, Paint paint)   
`绘制弧形或扇形 x, y, radius 这三个参数是圆的基本信息，最后一个参数 dir 是画圆的路径的方向`  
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
`绘制文字 `  
drawText(String text, float x, float y, Paint paint)   
`画 Bitmap `  
drawBitmap(Bitmap bitmap, float left, float top, Paint paint)  
drawBitmap(Bitmap bitmap, Rect src, RectF dst, Paint paint)  
drawBitmap(Bitmap bitmap, Rect src, Rect dst, Paint paint)  
drawBitmap(Bitmap bitmap, Matrix matrix, Paint paint)    
`画自定义图形 `  
drawPath(Path path, Paint paint)   
`添加另一个 Path `  
addPath(Path path)   
``  
