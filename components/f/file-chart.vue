<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/r-rt0smax.css';
import '../../css/l/lcgbj077i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="r-rt0smax"/><path class="lcgbj077i"/><line x1="8.5" x2="8.5" y1="17" y2="14.5"/><line x1="12" x2="12" y1="17" y2="11.5"/><line x1="15.5" x2="15.5" y1="17" y2="13"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:file-chart" /></template>
