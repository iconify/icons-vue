<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/r-rt0smax.css';
import '../../css/l/lcgbj077i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="r-rt0smax"/><path class="lcgbj077i"/><line x1="4.5" x2="19.5" y1="12" y2="12"/><line x1="4.5" x2="19.5" y1="16.5" y2="16.5"/><line x1="9.5" x2="9.5" y1="12" y2="21"/><line x1="14.5" x2="14.5" y1="12" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:file-spreadsheet" /></template>
