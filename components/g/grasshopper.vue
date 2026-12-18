<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mt2khwbft.css';
import '../../css/q/q12b1wb9h.css';
import '../../css/l/l5twcvbqs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mt2khwbft"/><circle class="q12b1wb9h"/><path class="l5twcvbqs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:grasshopper" /></template>
