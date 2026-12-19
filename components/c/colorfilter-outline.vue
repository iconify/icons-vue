<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/d2q2i-3pg.css';
import '../../css/d/d9iuge1qs.css';
import '../../css/f/fe2etrbnw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="d2q2i-3pg"/><path class="d9iuge1qs"/><path class="fe2etrbnw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:colorfilter-outline" /></template>
