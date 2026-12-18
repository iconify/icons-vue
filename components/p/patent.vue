<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/nh234736g.css';
import '../../css/d/d4dh86s2q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="nh234736g"/><path class="d4dh86s2q"/><line x1="10.75" x2="13.25" y1="16.25" y2="16.25"/><line x1="8" x2="16" y1="18.75" y2="18.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:patent" /></template>
