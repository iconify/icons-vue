<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/ghk4xcbte.css';
import '../../css/h/hfzlmm7bd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ghk4xcbte"/><line x1="6.5" x2="13.75" y1="15.5" y2="8.25"/><line x1="6.5" x2="4" y1="15.5" y2="18"/><path class="hfzlmm7bd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:autumn" /></template>
