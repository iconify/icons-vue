<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/oj1llq3vo.css';
import '../../css/i/irhdcnbyw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="2.5" x2="21.5" y1="4" y2="4"/><path class="oj1llq3vo"/><path class="irhdcnbyw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:presentation" /></template>
