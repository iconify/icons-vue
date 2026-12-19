<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xgc2ttbtk.css';
import '../../css/t/twdov45uv.css';
import '../../css/m/mjv52wb_w.css';
import '../../css/b/bf_d2nbda.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xgc2ttbtk"/><path class="twdov45uv"/><path class="mjv52wb_w"/><path class="bf_d2nbda"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ticket-star" /></template>
