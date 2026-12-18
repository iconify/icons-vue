<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i61z3eb5g.css';
import '../../css/s/sv3e5m-jy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i61z3eb5g"/><line x1="10.5" x2="17.5" y1="8.5" y2="8.5"/><path class="sv3e5m-jy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:logs-search" /></template>
