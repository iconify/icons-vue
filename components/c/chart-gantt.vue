<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.5" x2="3.5" y1="3" y2="21"/><line x1="7" x2="11" y1="5" y2="5"/><line x1="9.5" x2="14.5" y1="9.5" y2="9.5"/><line x1="13" x2="18" y1="14" y2="14"/><line x1="16" x2="20" y1="18.5" y2="18.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chart-gantt" /></template>
