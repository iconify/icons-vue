<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/ddx28hbbj.css';
import '../../css/u/uorc4bcwc.css';
import '../../css/r/ri2r5v94g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ddx28hbbj"/><path class="uorc4bcwc"/><path class="ri2r5v94g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:slider-vertical-2-bulk" /></template>
