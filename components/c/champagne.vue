<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dk2v6bcis.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dk2v6bcis"/><line x1="13.95" x2="14.21" y1="4.82" y2="3.34"/><line x1="15.08" x2="16.72" y1="5.54" y2="4.39"/><line x1="15.37" x2="16.85" y1="6.84" y2="7.1"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:champagne" /></template>
