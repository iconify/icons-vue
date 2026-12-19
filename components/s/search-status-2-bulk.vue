<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/ez8y7mbwl.css';
import '../../css/h/hzxdzgbrd.css';
import '../../css/x/xbudu6g2x.css';
import '../../css/d/d58xes95r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ez8y7mbwl"/><path class="hzxdzgbrd"/><path class="xbudu6g2x"/><path class="d58xes95r"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:search-status-2-bulk" /></template>
