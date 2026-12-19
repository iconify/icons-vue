<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/ew6244cld.css';
import '../../css/k/k23azmb9q.css';
import '../../css/x/x4u7jsbnp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ew6244cld"/><path class="k23azmb9q"/><path class="x4u7jsbnp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:book-square-outline" /></template>
