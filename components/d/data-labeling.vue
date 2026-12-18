<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/c2fmr624q.css';
import '../../css/h/h0zhr4b7v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c2fmr624q"/><circle class="h0zhr4b7v"/><line x1="6.5" x2="11" y1="12" y2="12"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:data-labeling" /></template>
