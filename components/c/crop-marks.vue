<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/j3uytbbjl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="j3uytbbjl"/><line x1="7.5" x2="7.5" y1="2.75" y2="4.5"/><line x1="2.75" x2="4.5" y1="7.5" y2="7.5"/><line x1="16.5" x2="16.5" y1="2.75" y2="4.5"/><line x1="19.5" x2="21.25" y1="7.5" y2="7.5"/><line x1="16.5" x2="16.5" y1="19.5" y2="21.25"/><line x1="19.5" x2="21.25" y1="16.5" y2="16.5"/><line x1="7.5" x2="7.5" y1="19.5" y2="21.25"/><line x1="2.75" x2="4.5" y1="16.5" y2="16.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:crop-marks" /></template>
