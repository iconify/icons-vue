<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mlnzubcey.css';
import '../../css/k/k7mwl5bqu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3" x2="21" y1="4" y2="4"/><line x1="9.5" x2="9.5" y1="4" y2="6"/><path class="mlnzubcey"/><path class="k7mwl5bqu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:coat-rack" /></template>
