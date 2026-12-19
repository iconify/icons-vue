<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/rt9p640vp.css';
import '../../css/h/hzayoqs7g.css';
import '../../css/c/cir84wb_f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="rt9p640vp"/><path class="hzayoqs7g"/><path class="cir84wb_f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:star-slash-outline" /></template>
