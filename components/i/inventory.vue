<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mgky0zb7f.css';
import '../../css/r/ru760hl1s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4" x2="4" y1="3" y2="21"/><line x1="20" x2="20" y1="3" y2="21"/><line x1="4" x2="20" y1="10.5" y2="10.5"/><line x1="4" x2="20" y1="19" y2="19"/><path class="mgky0zb7f"/><line x1="11.5" x2="11.5" y1="7" y2="10.5"/><path class="ru760hl1s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:inventory" /></template>
