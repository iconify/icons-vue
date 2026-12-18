<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/at9vis2lk.css';
import '../../css/f/fou8_rbhl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="at9vis2lk"/><line x1="16.5" x2="21" y1="12.5" y2="12.5"/><path class="fou8_rbhl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:frying-pan" /></template>
