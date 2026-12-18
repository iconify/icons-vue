<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/nh234736g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="nh234736g"/><line x1="10.25" x2="10.25" y1="8.5" y2="15.5"/><line x1="13.75" x2="13.75" y1="8.5" y2="15.5"/><line x1="8.5" x2="15.5" y1="10.25" y2="10.25"/><line x1="8.5" x2="15.5" y1="13.75" y2="13.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:page-number" /></template>
