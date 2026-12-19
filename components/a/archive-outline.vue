<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/d3856lbtx.css';
import '../../css/c/clmv4abzk.css';
import '../../css/d/d0tdslk7b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="d3856lbtx"/><path class="clmv4abzk"/><path class="d0tdslk7b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:archive-outline" /></template>
