<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/oetp37-qc.css';
import '../../css/c/cja3s7bly.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="oetp37-qc"/><line x1="8" x2="8" y1="3" y2="21"/><path class="cja3s7bly"/><line x1="11" x2="14.5" y1="8" y2="8"/><line x1="11" x2="14.5" y1="12" y2="12"/><line x1="11" x2="13" y1="16" y2="16"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:planner" /></template>
