<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dr4ov46zg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3" x2="17.5" y1="12" y2="12"/><path class="dr4ov46zg"/><line x1="5" x2="8.5" y1="5.5" y2="12"/><line x1="5" x2="8.5" y1="18.5" y2="12"/><line x1="10.5" x2="14" y1="5.5" y2="12"/><line x1="10.5" x2="14" y1="18.5" y2="12"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chart-fishbone" /></template>
