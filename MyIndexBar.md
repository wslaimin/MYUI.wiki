# MyIndexBar
## public class MyIndexBar extends View
列表索引条
 
### XML attributes
attribute|format|description
---|---|---
verticalSpace|dimension|垂直距离
textColor|color|未被选中文本颜色
indexColor|color|选中文本颜色
textSize|dimension|文本大小
indexs|reference|索引数组
android:gravity|null|索引位置


### Methods
modifier and type|method and description
---|---
public void|setTextSize(int)<br>设置文本大小
public float|getTextSize()<br>获取文本大小
public void|setTextColor(int)<br>设置文本颜色
public int|getTextColor()<br>获取文本颜色
public void|setIndexColor(int)<br>设置选中文本颜色
public int|getIndexColor()<br>获取选中文本颜色
public float|getVerticalSpace()<br>获取垂直距离
public void|setVerticalSpace(float)<br>设置垂直距离
public List|getIndexs()<br>获取索引列表
public void|setIndexs(List)<br>设置索引列表
public int|getGravity()
public void|setGravity(int)<br>设置文本Gravity
public IndexListener|getIndexListener()<br>获取索引监听器
public void|setIndexListener(MyIndexBar.IndexListener)<br>设置索引监听器
public String|getIndexStr(int)<br>获取索引文本

# MyIndexBar.IndexListener
## public static interface class MyIndexBar.IndexListener
索引监听器
### Methods
modifier and type|method and description
---|---
public void|index(int, float, float)<br>选中索引回调
public void|over()<br>索引结束回调

