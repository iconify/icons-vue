<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/o/o6a3awbrb.css';
import '../../css/z/zh6gwiunw.css';
import '../../css/f/fy_tjjfgs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="o6a3awbrb"/><path class="zh6gwiunw"/><path class="fy_tjjfgs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:color-swatch-bold" /></template>
