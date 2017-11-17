`基础知识：绘制的坐标系，左上角的圆点是（0,0） 右下为正，左上为负`

`填充颜色`</br>

drawColor(@ColorInt int color)</br>

`画圆`</br>

drawCircle(float centerX, float centerY, float radius, Paint paint)</br>

`画椭圆`</br>

drawOval(float left, float top, float right, float bottom, Paint paint)</br> 
`画矩形`</br>
drawRect(float left, float top, float right, float bottom, Paint paint)</br> 
`画圆角矩形`</br>
drawRoundRect(float left, float top, float right, float bottom, float rx, float ry, Paint paint)</br>
`绘制文字 `</br>
drawText(String text, float x, float y, Paint paint)</br> 
`画自定义图形 `</br>
drawPath(Path path, Paint paint)</br> 
`画 Bitmap `</br>
drawBitmap(Bitmap bitmap, float left, float top, Paint paint)</br>
drawBitmap(Bitmap bitmap, Rect src, RectF dst, Paint paint)</br>
drawBitmap(Bitmap bitmap, Rect src, Rect dst, Paint paint)</br>
drawBitmap(Bitmap bitmap, Matrix matrix, Paint paint)</br></br>
`画点`</br>
drawPoint(float x, float y, Paint paint)</br> 
`画点（批量）`</br>
drawPoints(float[] pts, int offset, int count, Paint paint)</br>
drawPoints(float[] pts, Paint paint)</br> 
`画线`</br>
drawLine(float startX, float startY, float stopX, float stopY, Paint paint)</br> 
`画线（批量）`</br>
drawLines(float[] pts, int offset, int count, Paint paint)</br>
drawLines(float[] pts, Paint paint)</br> 