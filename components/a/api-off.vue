<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dipcs5bon.css';
import '../../css/k/ki82i2bhg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dipcs5bon"/><line x1="3" x2="8.5" y1="12.75" y2="12.75"/><path class="ki82i2bhg"/><line x1="3" x2="21" y1="3" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:api-off" /></template>
