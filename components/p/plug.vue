<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/ofmswczdf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ofmswczdf"/><line x1="9" x2="9" y1="7" y2="3"/><line x1="15" x2="15" y1="7" y2="3"/><line x1="12" x2="12" y1="16.5" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:plug" /></template>
