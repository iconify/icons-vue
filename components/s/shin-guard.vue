<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i992accyc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i992accyc"/><line x1="4.5" x2="19.5" y1="8.5" y2="8.5"/><line x1="4.5" x2="19.5" y1="15" y2="15"/><line x1="12" x2="12" y1="10.75" y2="12.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:shin-guard" /></template>
