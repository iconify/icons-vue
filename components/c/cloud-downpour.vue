<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/ddd1lvb-z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ddd1lvb-z"/><line x1="7" x2="5.5" y1="15.75" y2="21"/><line x1="10.5" x2="9" y1="15.75" y2="21"/><line x1="14" x2="12.5" y1="15.75" y2="21"/><line x1="17.5" x2="16" y1="15.75" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cloud-downpour" /></template>
