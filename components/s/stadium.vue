<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rb8l6sbtx.css';
import '../../css/d/dk-duxb0j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rb8l6sbtx"/><path class="dk-duxb0j"/><line x1="7.5" x2="7.5" y1="12.03" y2="18.53"/><line x1="12" x2="12" y1="12.5" y2="19"/><line x1="16.5" x2="16.5" y1="12.03" y2="18.53"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:stadium" /></template>
