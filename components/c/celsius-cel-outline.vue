<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/x/xffin7tov.css';
import '../../css/j/jr858fbfr.css';
import '../../css/m/muh2glplc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="xffin7tov"/><path class="jr858fbfr"/><path class="muh2glplc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:celsius-cel-outline" /></template>
