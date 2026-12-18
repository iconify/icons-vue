<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/yly2b1brz.css';
import '../../css/r/r2o0_9b8a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="yly2b1brz"/><line x1="13.25" x2="21" y1="20.5" y2="20.5"/><path class="r2o0_9b8a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:tsunami" /></template>
