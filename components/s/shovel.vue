<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/z74bp-bqs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="z74bp-bqs"/><line x1="16.36" x2="19.86" y1="4.14" y2="7.64"/><line x1="18.11" x2="11.11" y1="5.89" y2="12.89"/><line x1="11.11" x2="8.89" y1="12.89" y2="15.11"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:shovel" /></template>
