<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/p9zn84b6h.css';
import '../../css/u/ucx9hobjr.css';
import '../../css/m/moljrvb-h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="p9zn84b6h"/><circle class="ucx9hobjr"/><circle class="moljrvb-h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bat" /></template>
