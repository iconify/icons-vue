<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/ty-k-qafl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ty-k-qafl"/><line x1="10" x2="9.25" y1="6.5" y2="10"/><line x1="14" x2="14.75" y1="6.5" y2="10"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:takeaway-box" /></template>
