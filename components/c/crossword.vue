<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/h8kzdhoiz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h8kzdhoiz"/><line x1="7.5" x2="7.5" y1="7.5" y2="12"/><line x1="12" x2="12" y1="7.5" y2="12"/><line x1="16.5" x2="16.5" y1="7.5" y2="12"/><line x1="12" x2="16.5" y1="7.5" y2="7.5"/><line x1="12" x2="16.5" y1="12" y2="12"/><line x1="12" x2="16.5" y1="16.5" y2="16.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:crossword" /></template>
