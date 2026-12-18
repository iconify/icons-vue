<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mb4fs0y8j.css';
import '../../css/y/ym7spzjeu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="mb4fs0y8j"/><circle class="ym7spzjeu"/><line x1="7.75" x2="16.25" y1="17.5" y2="17.5"/><line x1="18.5" x2="15.5" y1="17.5" y2="4.5"/><line x1="13.5" x2="17.5" y1="4.5" y2="4.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:scooter" /></template>
