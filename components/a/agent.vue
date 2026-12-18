<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u5yqujbuf.css';
import '../../css/r/r0ou64hec.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="u5yqujbuf"/><line x1="7.5" x2="7.5" y1="13.5" y2="16"/><line x1="12" x2="12" y1="13.5" y2="16"/><path class="r0ou64hec"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:agent" /></template>
