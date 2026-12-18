<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bynrauo9w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bynrauo9w"/><line x1="7.28" x2="8.7" y1="14.92" y2="16.33"/><line x1="12.05" x2="10.64" y1="14.76" y2="13.35"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:carrot" /></template>
