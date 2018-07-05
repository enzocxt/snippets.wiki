### www-data 用户/组
在 debian/ubuntu 上，www-data是默认运行web服务的用户/组，一般在通过apt安装web服务程序时生成。搭建web服务的文件夹/文件一般要设置成www-data的。

### get book info from MySQL
```javascript
$.ajax({
  cache: false,
  type: "GET",
  dataType: "html",
  url: "/luminocity/book_info.php",		// for localhost
  data: "book="+hashes[1]+"&type="+hashes[2],
  success: function(resultdata) {
    var thissection = $(".description");
    thissection.html(resultdata);
  }
})
```

### 上传图片
<html>
<head>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.2/js/bootstrap.min.js"></script>
</head>
<body>
<form id="upload-image-form" action="" method="post" enctype="multipart/form-data">
  <div id="image-preview-div" style="display: none">
    <label for="exampleInputFile">Selected image:</label>
    <br>
    <div id="preview-block">
    </div>
  </div>
  <div class="form-group">
    输入图书缩写名称：<input type="text" name="bname" id="bname">
    <input type="file" name="file[]" id="file" multiple size="50" required>
  </div>
  <button class="btn btn-lg btn-primary" id="upload-button" type="submit" disabled>Upload image</button>
</form>
</body>
</html>

```html
<form id="upload-image-form" action="" method="post" enctype="multipart/form-data">
  <div id="image-preview-div" style="display: none">
    <label for="exampleInputFile">Selected image:</label>
    <br>
    <div id="preview-block">
      <!--<img id="preview-img" src="noimage">-->
    </div>
  </div>
  <div class="form-group">
    输入图书缩写名称：<input type="text" name="bname" id="bname">
    <!-- 这里 name="file[]" 后面如果不加括号的话，php里只会收到一个 file -->
    <input type="file" name="file[]" id="file" multiple size="50" required>
  </div>
  <button class="btn btn-lg btn-primary" id="upload-button" type="submit" disabled>Upload image</button>
</form>
```