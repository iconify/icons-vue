<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/itusokvua.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="itusokvua"/><line x1="12" x2="10.75" y1="8.25" y2="11.5"/><line x1="12" x2="13.25" y1="8.25" y2="11.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:sack" /></template>
