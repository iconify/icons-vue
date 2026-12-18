<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rb9x1q2px.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="7.5" x2="16.5" y1="12" y2="12"/><path class="rb9x1q2px"/><line x1="4" x2="4" y1="4" y2="20"/><line x1="20" x2="20" y1="4" y2="20"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:fit-width" /></template>
