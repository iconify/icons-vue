<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/l907pxb2w.css';
import '../../css/o/o34m2rqap.css';
import '../../css/g/g5uaad0ks.css';
import '../../css/e/e55wjbrbq.css';
import '../../css/c/cir84wb_f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="l907pxb2w"/><path class="o34m2rqap"/><path class="g5uaad0ks"/><path class="e55wjbrbq"/><path class="cir84wb_f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:camera-slash-outline" /></template>
