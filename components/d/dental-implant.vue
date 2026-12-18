<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/nktyzl17b.css';
import '../../css/w/wi-btgsrw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="nktyzl17b"/><line x1="8.5" x2="15.5" y1="12.75" y2="12.75"/><path class="wi-btgsrw"/><line x1="8.75" x2="15.25" y1="16" y2="16"/><line x1="10" x2="10" y1="10" y2="12.75"/><line x1="14" x2="14" y1="10" y2="12.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:dental-implant" /></template>
