# 如何使用云开发进行图片上传

## 初始化

首先我们要引入tcb-js-sdk

#### 方法一：通过CND引入

```javascript
<script src="//imgcache.qq.com/qcloud/tcbjs/${version}/tcb.js"></script>
<script>
  const app = tcb.init({
    env: 'your-env-id'
  });
const auth = app.auth({
  persistence: 'local'
});//根据情况设置登录验证
</script>
```

最新的版本号 version 可以前往 [NPM](https://www.npmjs.com/package/tcb-js-sdk) 查看。

#### 方法二：通过包管理引入

```javascript
#npm
npm install tcb-js-sdk -S
# yarn
yarn add tcb-js-sdk
```

紧接着在项目源码中引入模块

```javascript
import tcb from 'tcb-js-sdk';

const app = tcb.init({
  env: 'your-env-id'
})
```

## 编写好Body部分

首先我们写一个input用于上传file(设置好accept)，再再其外面加一个漂亮的框，最后写两个div分别用于上传按钮与预览图片

```html
<body>
    <div id="upload" ><input id="pic"  type="file" accept="image/png,image/jpg,image/jpeg" name="pic" />
+</div>
    <div id="summit" onclick="upload()">上传</div>
    <div id="preview"></div>
</body>
```

稍用CSS美化一下

```css
<style type="text/css">
    *{
      margin: 0;
      padding: 0;
    }
    #upload{
      margin: auto;
      height: 100px;
      width: 100px;
      border-radius: 50%;
      border: 4px solid #2970f6;
      font-size: 100px;
      text-align: center;
      color:#2970f6;
      line-height: 92px;
      cursor: pointer;
      overflow: hidden;
      position: relative;
    }
    #upload  input {
      position: absolute;
    font-size: 0px;
    opacity: 0;
    filter: alpha(opacity=0);
    cursor: pointer;
    width: 100px;
    height: 100px;
    left: 0;
}
    #preview{
      width: 600px;
      height: 600px;
      margin: auto;
      background-position: center;
      background-repeat: no-repeat;
      background-size:cover;
    }
    #summit{
      margin: auto;
      width: 100px;
      border-radius: 20px;
      text-align: center;
      border-width: 2px;
      border-style: solid;
      border-color: #2970f6;
      font-size: 18px;
      padding: 5px 10px;
      box-sizing: border-box;
      color: rgb(255, 255, 255);
      background-color: #2970f6;
      cursor: pointer;
    }
    </style>
```

如果不出意外会得到以下效果

![](https://796b-ykc-151533-1300648722.tcb.qcloud.la/1.png?sign=3d1d6781343efcbaa540f7238968b0b3&t=1592477983)

## JS部分

#### 获取File

```javascript
var fileinput = document.getElementById('pic'),
    preview = document.getElementById('preview');
fileinput.addEventListener('change',function(){//监听change事件
  if (!fileinput.value) {//有无文件判断
        console.log('no pic');
        return;
    }
    else{
      console.log('success')
    }
  var file = fileinput.files[0];//获取文件
  if (file.type !== 'image/jpeg' && file.type !== 'image/png' && file.type !== 'image/jpg') {//判断文件是否符合img
        alert('仅支持jpeg和png');
        fileinput.value = '';
        preview.style.backgroundImage = 'url(#)';
        return;
    }else{
      var reader = new FileReader();
      reader.onload = function(e){
      var data = e.target.result;
      preview.style.backgroundImage = 'url(' + data + ')';
  }
      reader.readAsDataURL(file);
      console.log(file.name)
    }

})
```

#### 使用uploadFile API上传图片到云储存

```javascript
function upload(){
    app
  .uploadFile({
    // 云端路径
    cloudPath: document.getElementById('pic').files[0].name,
    // 需要上传的文件，File 类型
    filePath: document.getElementById('pic').files[0]
  })
  .then(res => {
    // 返回文件 ID
    console.log(res.fileID)
    console.log('上传成功')
  })
}
```

最后我们在控制台会得到console.log的信息(包含了文件ID) 最后图片可以在云储存上找到

## 部署到云开发静态网站托管

#### 开通静态网页托管能力

进入[控制台/环境/静态网站](https://console.cloud.tencent.com/tcb/hosting)选项，点击**开始使用**按钮即可开通静态网站服务，开通过程需要 3~5 分钟。

#### 使用Cloudbase Cli进行部署

首先进行腾讯云登录

```
tcb login
```

登录完成后，在工程目录下键入

```
# localPath为本地目录 CloudPath为储存空间目录 envid为云环境ID

tcb hosting:deploy localPath cloudPath -e envId

# 将当前目录的文件部署到根目录
cloudbase hosting:deploy . -e envId

# 将 static 目录下的 index.js 文件部署到 static/index.js
cloudbase hosting:deploy ./static/index.js static/index.js -e envId
```

最后可根据提示打开部署完成后的地址

## 总结

本文[示例](https://github.com/Handsomedoggy/cloudbase-image-upload-example)源码已上传到GitHub仓库

本文[示例](https://ykc-151533.tcloudbaseapp.com/cloudbase-image-upload-example/)介绍如何使用云开发上传图片至云储存，更多的使用还可以使用[云开发拓展能力](https://docs.cloudbase.net/extension/abilities/image-examination.html)去进行图像安全审核、图像标签、图像处理等。更好玩云开发技巧、实例可关注微信公众号--腾讯云云开发 以及访问[腾讯云云开发](https://www.cloudbase.net/)官网

