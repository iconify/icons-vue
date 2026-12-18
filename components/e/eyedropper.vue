<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fsci3_hps.css';
import '../../css/q/qpg8p9j9h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fsci3_hps"/><line x1="9.66" x2="15.31" y1="8.69" y2="14.34"/><path class="qpg8p9j9h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:eyedropper" /></template>
