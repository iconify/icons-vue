<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/x47k-bw1r.css';
import '../../css/g/gjijek4_k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="x47k-bw1r"/><line x1="4" x2="12.5" y1="4" y2="12.5"/><path class="gjijek4_k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrow-square-in" /></template>
