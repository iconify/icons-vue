<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k8fs5_c4q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-phone-corner-fill-sharp" /></template>
<style>
.k8fs5_c4q {
  fill: currentColor;
  d: path("M15.667 10H13a2.99 2.99 0 0 0-3 3v.906a10.1 10.1 0 0 0 1.82 5.783c.117.168.18.368.18.573V21a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1V3a1 1 0 0 1 1-1h8c.265 0 .52.105.707.293l6 6A1 1 0 0 1 20 9v1.669a1.002 1.002 0 0 1-1.707.707l-.501-.501A3 3 0 0 0 15.667 10M13 8h4l-4-4Zm-1 5.889V13a1 1 0 0 1 1-1h2.667a1 1 0 0 1 .928.629l.889 2.222a1 1 0 0 1-.221 1.078l-.627.627l.808.808l.627-.627a1 1 0 0 1 1.078-.221l2.222.889a1 1 0 0 1 .629.928V21a1 1 0 0 1-1 1h-.889A8.11 8.11 0 0 1 12 13.889");
}

</style>
