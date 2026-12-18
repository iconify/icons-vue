<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sln_sxyrf.css';
import '../../css/l/lu1yo6pva.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sln_sxyrf"/><path class="lu1yo6pva"/><line x1="12.5" x2="18.5" y1="11.5" y2="14"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chart-map" /></template>
