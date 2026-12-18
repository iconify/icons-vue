<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kw4qoacpq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kw4qoacpq"/><line x1="12" x2="12" y1="12" y2="5.25"/><line x1="12" x2="17.23" y1="12" y2="10.3"/><line x1="12" x2="15.23" y1="12" y2="16.45"/><line x1="12" x2="9.35" y1="12" y2="15.64"/><line x1="12" x2="7.72" y1="12" y2="10.61"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chart-polar" /></template>
