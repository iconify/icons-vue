<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vi63d9bwc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vi63d9bwc"/><line x1="10.5" x2="13.5" y1="3" y2="3"/><line x1="21" x2="21" y1="10.5" y2="13.5"/><line x1="10.5" x2="13.5" y1="21" y2="21"/><line x1="3" x2="3" y1="10.5" y2="13.5"/><line x1="6.25" x2="17.75" y1="6.25" y2="17.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:screenshot-off" /></template>
