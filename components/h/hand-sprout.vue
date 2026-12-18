<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/njmoq_b4w.css';
import '../../css/n/nvcjllbuw.css';
import '../../css/r/rlhjhybpa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3" x2="3" y1="12.5" y2="20.5"/><path class="njmoq_b4w"/><path class="nvcjllbuw"/><line x1="12.5" x2="12.5" y1="12.5" y2="8.5"/><path class="rlhjhybpa"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:hand-sprout" /></template>
