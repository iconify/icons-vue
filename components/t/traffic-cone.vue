<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/y4t4cwb9q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="y4t4cwb9q"/><line x1="3.5" x2="20.5" y1="20" y2="20"/><line x1="9.37" x2="14.63" y1="9.5" y2="9.5"/><line x1="8.03" x2="15.97" y1="14.5" y2="14.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:traffic-cone" /></template>
