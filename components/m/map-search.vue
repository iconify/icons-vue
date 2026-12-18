<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/ti369_cwe.css';
import '../../css/h/hp0uvqbwq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ti369_cwe"/><line x1="9" x2="9" y1="4" y2="17.5"/><path class="hp0uvqbwq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:map-search" /></template>
