<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lj6jezbzr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.5" x2="15.5" y1="4.5" y2="4.5"/><line x1="3.5" x2="15.5" y1="8.5" y2="8.5"/><line x1="3.5" x2="5.5" y1="12" y2="12"/><line x1="8.5" x2="10.5" y1="12" y2="12"/><line x1="13.5" x2="15.5" y1="12" y2="12"/><line x1="3.5" x2="15.5" y1="15.5" y2="15.5"/><line x1="3.5" x2="10" y1="19.5" y2="19.5"/><path class="lj6jezbzr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:widow-control" /></template>
