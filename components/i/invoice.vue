<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/r-rt0smax.css';
import '../../css/q/qnjbh7bat.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="r-rt0smax"/><path class="qnjbh7bat"/><line x1="12" x2="12" y1="8" y2="9.75"/><line x1="12" x2="12" y1="16.75" y2="18.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:invoice" /></template>
