<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qvza_90wq.css';
import '../../css/u/u8ftc3bzh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qvza_90wq"/><line x1="5.5" x2="18.5" y1="9" y2="9"/><path class="u8ftc3bzh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:atm-search" /></template>
