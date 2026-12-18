<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lcnjfkbcr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lcnjfkbcr"/><line x1="9.5" x2="12.5" y1="10.5" y2="7.5"/><line x1="10.5" x2="14.5" y1="13.5" y2="9.5"/><line x1="12" x2="12" y1="17.25" y2="20.75"/><line x1="8.5" x2="15.5" y1="20.75" y2="20.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:mirror" /></template>
