<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/tudjbd2xs.css';
import '../../css/c/cbdxsjbkr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="tudjbd2xs"/><path class="cbdxsjbkr"/><line x1="7.25" x2="7.25" y1="13" y2="20"/><line x1="12" x2="12" y1="4" y2="20"/><line x1="16.75" x2="16.75" y1="13" y2="20"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:piano" /></template>
