<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/r-rt0smax.css';
import '../../css/l/lcgbj077i.css';
import '../../css/x/x3_pc-b7d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="r-rt0smax"/><path class="lcgbj077i"/><line x1="12" x2="12" y1="9.75" y2="18.5"/><line x1="9.5" x2="14.5" y1="18.5" y2="18.5"/><line x1="8.25" x2="15.75" y1="11" y2="11"/><path class="x3_pc-b7d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:file-legal" /></template>
