<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u9tm4pqzh.css';
import '../../css/a/axh674r-a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u9tm4pqzh"/><line x1="5.75" x2="7.75" y1="4.25" y2="4.25"/><path class="axh674r-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:seat-heater" /></template>
