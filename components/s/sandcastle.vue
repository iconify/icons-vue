<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/h_gj9z42a.css';
import '../../css/y/ysk_6qbaz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h_gj9z42a"/><line x1="12" x2="12" y1="8.5" y2="2.75"/><path class="ysk_6qbaz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:sandcastle" /></template>
