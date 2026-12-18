<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i_rz3acxf.css';
import '../../css/d/d8hwxtbrr.css';
import '../../css/e/epswyijkh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="i_rz3acxf"/><line x1="12" x2="12" y1="10.5" y2="12.5"/><rect class="d8hwxtbrr"/><line x1="12" x2="12" y1="15.5" y2="18.5"/><path class="epswyijkh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:office-chair" /></template>
