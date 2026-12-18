<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kevm67b-p.css';
import '../../css/v/v1nrllbdg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="kevm67b-p"/><line x1="14" x2="14" y1="3.5" y2="6.5"/><line x1="12" x2="16" y1="3.5" y2="3.5"/><path class="v1nrllbdg"/><line x1="2.75" x2="5.5" y1="10.25" y2="10.25"/><line x1="3.25" x2="4.75" y1="14" y2="14"/><line x1="2.75" x2="5.5" y1="17.75" y2="17.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:benchmark" /></template>
