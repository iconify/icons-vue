<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cjyw1zbyz.css';
import '../../css/l/l9lgf6b8e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cjyw1zbyz"/><path class="l9lgf6b8e"/><line x1="7.5" x2="7.5" y1="4.5" y2="3"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:caliper" /></template>
