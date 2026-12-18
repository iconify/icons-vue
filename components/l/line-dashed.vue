<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4" x2="6.5" y1="20" y2="17.5"/><line x1="8.5" x2="11" y1="15.5" y2="13"/><line x1="13" x2="15.5" y1="11" y2="8.5"/><line x1="17.5" x2="20" y1="6.5" y2="4"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:line-dashed" /></template>
