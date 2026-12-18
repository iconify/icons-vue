<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/nh234736g.css';
import '../../css/l/l-utumosc.css';
import '../../css/p/pea-3ybrh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="nh234736g"/><circle class="l-utumosc"/><line x1="7.25" x2="16.75" y1="9.75" y2="9.75"/><path class="pea-3ybrh"/><line x1="9" x2="15" y1="17.75" y2="17.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:passport" /></template>
