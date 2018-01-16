
### 1、引入文件
```html
   <link href="themes/default/css/umeditor.css" type="text/css" rel="stylesheet">

   <script type="text/javascript" src="third-party/jquery.min.js"></script>
   <script type="text/javascript" src="umeditor.config.js"></script>
   <script type="text/javascript" src="umeditor.min.js"></script>
   <script type="text/javascript" src="lang/zh-cn/zh-cn.js"></script>
```
### 2、config 配置
基本配置
```javascript
   UMEDITOR_HOME_URL : URL,//为编辑器实例添加一个路径，这个不能被注释
   //图片上传配置区
   imageUrl:Kop.serverUrl+'/file/fileUpload', //图片上传提交地址
   imagePath:""                     //图片修正地址，引用了fixedImagePath,如有特殊需求，可自行配置
   imageFieldName:"file" 
   toolbar:[
       'source | undo redo | bold italic underline strikethrough | superscript subscript | forecolor backcolor | removeformat |',
       'insertorderedlist insertunorderedlist | selectall cleardoc paragraph | fontfamily fontsize' ,
        '| justifyleft justifycenter justifyright justifyjustify |',
        'link unlink | emotion image video  | map',
        '| horizontal print preview fullscreen', 'drafts', 'formula'
   ]
```
### 3、html使用
```html
   <div>
       <script type="text/plain" id="myEditor" style="width:1000px;height:240px;">
           <p>这里我可以写一些输入提示</p>
       </script>
   </div>
```
### 4、js创建编辑器
```javascript
   //实例化编辑器
    var um = UM.getEditor('myEditor');
```
### 5、常用的方法
1. 获得整个html的内容<br>
   `um.getAllHtml();`
2. **获得编辑器的内容**<br>
   **`um.getContent();`**
3. 获得编辑器的带格式的纯文本内容<br>
   `um.getPlainTxt();`

4. **获得编辑器的纯文本内容**<br>
   **`um.getContentTxt();`**

5. **设置编辑器的内容**<br>
   **`um.setContent(content,isAppendTo);`**<br>
   注：isAppendTo为true是追加
6. 设为不可编辑<br>
   `um.setDisabled();`

7. 允许编辑<br>
   `um.setDisabled();`

8. 判断编辑器里是否有内容<br>
   `um.hasContents();`

9. 隐藏编辑器<br>
   `um.setHide();`
10. 显示编辑器<br>
   `um.setShow();`
11. 设置编辑器的高度<br>
   `um.setHeight(height);`
12. 设置编辑器的宽度<br>
   `um.setWidth(width);`
13. **删除编辑器**<br>
   **`um.destroy();`**
