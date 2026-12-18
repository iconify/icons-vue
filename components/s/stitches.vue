<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4.5" x2="19.5" y1="19.5" y2="4.5"/><line x1="5.75" x2="9.25" y1="14.75" y2="18.25"/><line x1="8.75" x2="12.25" y1="11.75" y2="15.25"/><line x1="11.75" x2="15.25" y1="8.75" y2="12.25"/><line x1="14.75" x2="18.25" y1="5.75" y2="9.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:stitches" /></template>
