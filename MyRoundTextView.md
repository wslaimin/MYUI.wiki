# MyRoundTextView
## public class MyRoundTextView extends AppCompatTextView implements MyIRoundView
圆角文本
 
### XML attributes
attribute|format|description
---|---|---
android:topLeftRadius|null|左上角圆角半径
android:topRightRadius|null|右上角圆角半径
android:bottomLeftRadius|null|左下角圆角半径
android:bottomRightRadius|null|右下角圆角半径
strokeColor|color|描边颜色
strokeWidth|dimension|描边宽度
radius|dimension|所有圆角半径


### Methods
modifier and type|method and description
---|---
public void|setTopLeftRadius(float)<br>设置左上角圆角半径
public float|getTopLeftRadius()
public void|setTopRightRadius(float)<br>设置右上角圆角半径
public float|getTopRightRadius()
public void|setBottomRightRadius(float)<br>设置右下角圆角半径
public float|getBottomRightRadius()
public void|setBottomLeftRadius(float)<br>设置左下角圆角半径
public float|getBottomLeftRadius()
public void|setRadius(float)<br>设置角圆角半径
public void|setStrokeWidth(float)<br>设置描边宽度
public float|getStrokeWidth()
public void|setStrokeColor(int)<br>设置描边颜色
public int|getStrokeColor()

