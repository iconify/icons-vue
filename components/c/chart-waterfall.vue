<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gp_8x1bzb.css';
import '../../css/z/z0b6c2ukf.css';
import '../../css/h/hg51yxb4e.css';
import '../../css/k/kx0k5kbbq.css';
import '../../css/m/mltnncbik.css';
import '../../css/z/zxa1dszdi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="z0b6c2ukf"/><path class="hg51yxb4e"/><path class="kx0k5kbbq"/><path class="mltnncbik"/><path class="zxa1dszdi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:chart-waterfall" /></template>
