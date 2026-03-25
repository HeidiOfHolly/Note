## 活动

Generate Layout File 表示自动生成布局文件

Launcher Activity表示自动设置当前新建项目为主活动

任何Activity都应重新onCreate方法

项目中任何资源都会在R文件中生成一个相应的资源id

Toast是一种提醒方式，将短小的信息通知给用户，这些信息在一段时间后会自动消失

<item>用于创建某个菜单项

android：id指定唯一标识符，android：title指定名称

intent一般用于启动活动，启动服务，发送广播等场景

活动状态：运行状态，暂停状态，停止状态，销毁状态

生存期：完整生存期（onCreate到onDestroy之间经历的），可见生存期（onStart和onStop之间），前台生存期（onResume与onPause之间）

![image-20260321163834354](C:\Users\76626\AppData\Roaming\Typora\typora-user-images\image-20260321163834354.png)

活动启动模式：

standard：默认启动模式

singleTop：启动活动时如果发现返回栈栈顶已经是该活动则直接使用

singleTask：启动活动时若发现返回栈中已出现该活动的实例则直接调用

singleInstance：不同于前三种，该模式启动的活动会启用一个新的返回栈



为满足注销或退出功能，可用专门的集合类对所有活动进行管理



#### 本章提到的方法

setContentView方法可给当前活动加载一个布局，一般传入布局文件的id

findViewById方法课获取布局文件中定义的元素

setOnClickListener方法可为按钮注册一个监听器（用于连接用户操作与系统响应）

makeText方法可创建Toast对象，该方法需三个参数，1. Toast要求的上下文，2. Toast显示的内容，3. Toast显示时长

finish方法可销毁当前活动

Intent方法需两个参数，1.上下文，2. 指定想要启动的对象

startActivityForResult方法，用于启动活动，同时可在活动销毁时返回一个结果给上个活动

setResult方法，专门用于返回处理结果，一般只用RESULT_OK或RESULT_CANCELED者两个值，第二个参数返回带有数据的intent

killProcess用于杀掉一个进程，它仅接受一个id参数



onCreate：初始化操作

onStar：该方法在活动由不可见变为可见时调用

onResume：在准备与用户进行交互时调用，此时活动一定位于返回栈栈顶，且处于运行状态

onPause：在准备启动或恢复另一个活动时调用

onStop：在活动完全不可见时调用。如果是启动一个新对话框式活动，则onPause会执行但onStop不会

onDestroy：在活动被销毁前调用，之后活动的状态变为销毁状态

onRestart：在由停止变为运行之前调用





## UI

#### 常用控件

TestView：显示文本信息

Button

EditText：允许用户在控件中输入与编辑内容，并可在程序中对这些内容进行处理

ImageView：用于在界面展示图片的控件

ProgressBar：显示进度条

AlerDialog：在当前界面弹出一个对话框，该框置顶于所有界面元素之上，能屏蔽其他控件的交互能力

ProgressDialog：功能同上，但对话框中显示一个进度条



android：text 控件中的文字， 也可以通过在java文件中用setText方法来设置

android：layout_width 宽度

android：layout_height 高度

match_parent，fill_parent：当前控件大小与父布局大小一样

wrap_parent：当前控件大小刚好包含里面内容

android：gravity 文字对齐方式，可选值：top，bottom，left，right，center，可用“|”同时选定多个值

android：layout_gravity控制控件在父布局中的位置

android：hint 指定一段提示性文本

android：maxLines指定最大输入行数

android：src给ImageView指定图片

android：visibility 控件可见性，可选值：visible（可见），invisible（不可见但仍占据位置与大小），gone（不可见也不占位置）

android：orientation 排列方向 vertical垂直 horizontal水平（**垂直状态下高度不可选match_parent，水平下宽度不可选match_parent**）

droid：layout_weight 仅LinearLayout支持，用于直接指定控件在布局中所占的百分比

android:layout_alignParentLeft/Right/Top/Bottom左（等）边缘对齐

android:layout_toRightof 让一个控件在另一个控件右边，left同

android:layout_above 让一个控件在另一个控件的上面，below同



#### 基本布局

线性布局LinearLayout：该布局会将其所包含的控件在线性方向上依次排列

相对布局RelativeLayout：可以通过相对定位的方式让控件出现在布局的任何位置

帧布局FrameLayout：所有控件都会默认摆放在布局左上角

百分比布局：该布局允许直接指定控件在布局中所占的百分比







#### 方法





## 杂七杂八

dp是Android中用于指定控件大小，间距等属性的单位，与设备无关，只与屏幕尺寸有关

px（像素）是手机屏幕最小显示单位，与设备显示屏有关

sp是专门用于设置字体大小的

同分辨率的手机，屏幕越大，同dp的组件占屏幕越小

同尺寸的手机，即使分辨率不同，同dp的组件占屏幕的比例相同
