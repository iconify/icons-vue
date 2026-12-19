<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/w/wxfpqjbod.css';
import '../../css/m/moqcbwbfd.css';
import '../../css/m/muh2glplc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="wxfpqjbod"/><path class="moqcbwbfd"/><path class="muh2glplc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:link-circle-outline" /></template>
