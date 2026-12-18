<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/nvbcx7boi.css';
import '../../css/p/pyut6abqv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="nvbcx7boi"/><path class="pyut6abqv"/><line x1="12" x2="12" y1="16" y2="21"/><line x1="9" x2="15" y1="21" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:hospital-sign" /></template>
