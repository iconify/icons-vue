<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dhqsu6bad.css';
import '../../css/c/cwanqab8m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dhqsu6bad"/><line x1="4.5" x2="19.5" y1="8.5" y2="8.5"/><rect class="cwanqab8m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:case-file" /></template>
