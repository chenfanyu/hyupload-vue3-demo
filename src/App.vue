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
