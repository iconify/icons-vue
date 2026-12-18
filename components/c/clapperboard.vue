<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mfopdob8e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mfopdob8e"/><line x1="10" x2="7.5" y1="4" y2="9.5"/><line x1="16" x2="13.5" y1="4" y2="9.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:clapperboard" /></template>
