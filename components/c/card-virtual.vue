<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/ksu3j_03s.css';
import '../../css/y/yvfhaebug.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ksu3j_03s"/><line x1="2.5" x2="19.5" y1="8" y2="8"/><path class="yvfhaebug"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:card-virtual" /></template>
