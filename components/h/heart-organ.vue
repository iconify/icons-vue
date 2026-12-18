<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/d3x_mpb0m.css';
import '../../css/m/msdih1bfw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="d3x_mpb0m"/><path class="msdih1bfw"/><line x1="7" x2="7" y1="6.24" y2="3.25"/><line x1="10" x2="10" y1="5" y2="2.75"/><line x1="13" x2="13" y1="6.24" y2="3.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:heart-organ" /></template>
