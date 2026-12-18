<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u4q-ihb9q.css';
import '../../css/v/v1w2x1bdg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="u4q-ihb9q"/><circle class="v1w2x1bdg"/><line x1="9.53" x2="19" y1="13.97" y2="4.5"/><line x1="17.5" x2="20.5" y1="3" y2="6"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:measuring-wheel" /></template>
