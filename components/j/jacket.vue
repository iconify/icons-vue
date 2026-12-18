<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/we6p3cbov.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="we6p3cbov"/><line x1="12" x2="12" y1="5.5" y2="20.75"/><line x1="7.75" x2="16.25" y1="17.75" y2="17.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:jacket" /></template>
