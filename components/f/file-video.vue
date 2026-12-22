<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/v/vo4qmf9cp.css';
import '../../css/h/h5yspl0zz.css';
import '../../css/m/mdt2u9s_f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="vo4qmf9cp"/><path class="h5yspl0zz"/><path class="mdt2u9s_f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:file-video" /></template>
