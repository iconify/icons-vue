<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vfm-er0ha.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vfm-er0ha"/><line x1="8.72" x2="5.45" y1="13.21" y2="10.91"/><line x1="10.63" x2="9.09" y1="11.74" y2="7.51"/><line x1="13.37" x2="14.91" y1="11.74" y2="7.51"/><line x1="15.28" x2="18.55" y1="13.21" y2="10.91"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:croissant" /></template>
