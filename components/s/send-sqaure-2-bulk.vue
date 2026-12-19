<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/u/ur8eqnrlv.css';
import '../../css/s/sc413xb2r.css';
import '../../css/m/m76oyylwm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ur8eqnrlv"/><path class="sc413xb2r"/><path class="m76oyylwm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:send-sqaure-2-bulk" /></template>
