<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lz78jebvk.css';
import '../../css/e/erk7zubqa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lz78jebvk"/><line x1="2.75" x2="21.25" y1="19.5" y2="19.5"/><path class="erk7zubqa"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bush" /></template>
