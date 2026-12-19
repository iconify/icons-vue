<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/gm4ij9b4y.css';
import '../../css/v/vngrhnick.css';
import '../../css/v/va936tbbg.css';
import '../../css/e/ew6244cld.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="gm4ij9b4y"/><path class="vngrhnick"/><path class="va936tbbg"/><path class="ew6244cld"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:chart-square-outline" /></template>
