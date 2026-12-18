<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cksciobbc.css';
import '../../css/r/rzpg6dbgo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.5" x2="8.5" y1="21" y2="3"/><path class="cksciobbc"/><line x1="12" x2="12" y1="3.5" y2="5.5"/><line x1="12" x2="12" y1="9" y2="12"/><path class="rzpg6dbgo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:road-x" /></template>
