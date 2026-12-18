<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/w20ilc_uh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="w20ilc_uh"/><line x1="9.5" x2="6.5" y1="9.5" y2="6.5"/><line x1="14.5" x2="17.5" y1="9.5" y2="6.5"/><line x1="14.5" x2="17.5" y1="14.5" y2="17.5"/><line x1="9.5" x2="6.5" y1="14.5" y2="17.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:fullscreen" /></template>
