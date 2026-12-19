<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/dq7i7ui-s.css';
import '../../css/r/rrn7tcbmf.css';
import '../../css/e/ew6244cld.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="dq7i7ui-s"/><path class="rrn7tcbmf"/><path class="ew6244cld"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:trend-up-outline" /></template>
