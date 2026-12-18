<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xlskegixs.css';
import '../../css/t/tj49qp4rl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="xlskegixs"/><line x1="2.75" x2="21.25" y1="18.5" y2="18.5"/><path class="tj49qp4rl"/><line x1="7.5" x2="11.5" y1="14" y2="14"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chalkboard" /></template>
