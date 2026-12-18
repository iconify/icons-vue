<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lejc5nbfx.css';
import '../../css/j/jucxtr5eb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lejc5nbfx"/><line x1="8.5" x2="8.5" y1="3" y2="21"/><path class="jucxtr5eb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:utensils" /></template>
