<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/n2xha9bsb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="n2xha9bsb"/><line x1="8.5" x2="15.5" y1="3.5" y2="3.5"/><line x1="12" x2="12" y1="3.5" y2="6.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:propeller-plane" /></template>
