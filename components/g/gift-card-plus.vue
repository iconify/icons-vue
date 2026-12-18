<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/laaebfhia.css';
import '../../css/w/wgc2-ab4w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="laaebfhia"/><line x1="8.5" x2="8.5" y1="5" y2="19"/><line x1="2.5" x2="21.5" y1="11" y2="11"/><path class="wgc2-ab4w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:gift-card-plus" /></template>
