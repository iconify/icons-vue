<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/j/ju6nm9bdi.css';
import '../../css/p/p2yl56b4o.css';
import '../../css/q/qp2t27b0q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ju6nm9bdi"/><path class="p2yl56b4o"/><path class="qp2t27b0q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:user-octagon-outline" /></template>
