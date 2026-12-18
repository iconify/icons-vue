<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/nwm-7ab1y.css';
import '../../css/s/st_g3bc2e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="nwm-7ab1y"/><path class="st_g3bc2e"/><line x1="5.7" x2="18.3" y1="14" y2="14"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:step-stool" /></template>
