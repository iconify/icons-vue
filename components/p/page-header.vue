<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/nh234736g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="nh234736g"/><line x1="4.5" x2="19.5" y1="9" y2="9"/><line x1="9" x2="15" y1="5.75" y2="5.75"/><line x1="8" x2="16" y1="13" y2="13"/><line x1="8" x2="13" y1="16.75" y2="16.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:page-header" /></template>
