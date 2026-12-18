<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/st-cfobvf.css';
import '../../css/o/ov-j81gyz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="st-cfobvf"/><line x1="15.8" x2="20.75" y1="15.8" y2="20.75"/><path class="ov-j81gyz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:ai-search" /></template>
