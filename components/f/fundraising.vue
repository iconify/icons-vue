<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u4k5csbco.css';
import '../../css/m/mznr_fb0q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u4k5csbco"/><line x1="8" x2="8" y1="9.5" y2="17.25"/><path class="mznr_fb0q"/><line x1="16.5" x2="16.5" y1="5.5" y2="8"/><line x1="16.5" x2="16.5" y1="16" y2="18.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:fundraising" /></template>
