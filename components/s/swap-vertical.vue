<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/uo-hshi1h.css';
import '../../css/a/alliivber.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="8" x2="8" y1="20" y2="4"/><path class="uo-hshi1h"/><line x1="16" x2="16" y1="4" y2="20"/><path class="alliivber"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:swap-vertical" /></template>
