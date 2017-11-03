# Android 录音及声音播放

*Samon Yu*

参考：

http://blog.csdn.net/cxf7394373/article/details/8313980

https://www.2cto.com/kf/201408/326131.html

## 一：录音——MediaRecorder

![img](http://img.my.csdn.net/uploads/201212/18/1355810104_9352.gif)

一个可行的路径：（有的简写了）

1. 首先声明MediaRecorder的对象（Initial状态）

2. 进行初始化操作：

   setAudioSource（进入Initialized状态）

   setOutputFormat（设置输出格式，进入DSC模式）

   setOutputFile（设置输出文件名）

   setAudioEncoder（设置编码格式）

3. 准备（进入Prepared状态）

   ```java
   try{
   	prepare();
   }catch(IOException e){

   }
   ```

4. 开始录音

   `start();`

5. 结束录音

   `stop();`

6. 释放（生成文件）

   `release();`

## 二：声音播放——MediaPlayer

与前者差不多，基本步骤如下：

1. 声明MediaPlayer类的实例

2. 初始化操作

   `setDataSource(FileName)`

3. 开始播放

   `start();`

4. 释放

   `release();`

## 三：关于权限

```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.MOUNT_UNMOUNT_FILESYSTEMS"/>
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

