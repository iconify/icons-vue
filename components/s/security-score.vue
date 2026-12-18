<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/k6l9c_b_y.css';
import '../../css/d/dr9nwe_le.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="k6l9c_b_y"/><path class="dr9nwe_le"/><line x1="12" x2="14.5" y1="14" y2="11.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:security-score" /></template>
