<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/r_rkxyb0i.css';
import '../../css/o/obu2n0b9q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="r_rkxyb0i"/><line x1="12" x2="12" y1="13" y2="9.5"/><path class="obu2n0b9q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:investment" /></template>
