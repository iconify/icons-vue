<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/x/xqr60cbrx.css';
import '../../css/h/hnvnrpmut.css';
import '../../css/b/bub46qwub.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="xqr60cbrx"/><path class="hnvnrpmut"/><path class="bub46qwub"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:forward-item-bulk" /></template>
