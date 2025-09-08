# hyupload-vue3-demo

This template should help get you started developing with Vue 3 in Vite.

## Recommended IDE Setup

[VSCode](https://code.visualstudio.com/) + [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur).

## Customize configuration

See [Vite Configuration Reference](https://vite.dev/config/).

## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Compile and Minify for Production

```sh
npm run build
```

## hyupload-vue3 使用说明
实例工程可参考：
+ [hyupload-vue3-demo github](https://github.com/chenfanyu/hyupload-vue3-demo)
+ [hyupload-vue3-demo gitee](https://gitee.com/chenfanyu/hyupload-vue3-demo)

### 安装hyupload-vue3

```bash
npm install hyupload-vue3
```

### 引入 hyupload-vue2

```bash
import 'hyupload-vue3/dist/style.css';

```

### 在vue文件中使用

```javascript
<script setup>
import {
  hyupload
} from 'hyupload-vue3';
import {
  ref
} from 'vue';

const upload_url = ref('http://xxx.hyupload.com:8021');
const up_media_ext = ref('.mp4,.jpg,.jpeg,.png');
const maxfilesize = ref(2);
const handleSuccess = (file) => {
  console.log("上传成功的回调")
  console.log(file)
}
</script>

<template>
  <div class="wrapper">

    <hyupload
        :upload_maxfilesize="maxfilesize"
        :upload_url="upload_url"
        :up_media_ext="up_media_ext"
        :on-success="handleSuccess"
    />

  </div>
</template>

<style scoped>
</style>


```

### 组件属性

| 属性名称           | 说明                           | 类型                         |
| -------------- |------------------------------|------------------------------|
| upload_limit | 最大允许上传个数 | number |
| up_media_ext | 上传文件允许扩展名，逗号分隔，空为不限制         | string   |
| upload_url    | 上传服务器服务器地址                   | string             |
| on-success     | 上传成功的回调函数，用于下一步插入数据库或其他      | function |

on-success 回调示例
```json
{
  "result": "success",
  "msg": "file upload success!",
  "files": [
    {
      "name": "test1.png",
      "file": "test1.png",
      "url": "/upload/20250908/eb288662abcf3b52c784573059e39483.png",
      "path": "/home/media/upload/20250908/eb288662abcf3b52c784573059e39483.png",
      "filesize": "1388"
    }
  ]
}
```
