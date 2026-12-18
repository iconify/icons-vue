<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/ohe74w7ad.css';
import '../../css/d/d8gmdubsu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ohe74w7ad"/><line x1="11" x2="11" y1="17.5" y2="3.5"/><path class="d8gmdubsu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:ai-music" /></template>
