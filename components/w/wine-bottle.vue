<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/w-p0prlib.css';
import '../../css/q/q60rll86p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="w-p0prlib"/><line x1="10.25" x2="13.75" y1="6.5" y2="6.5"/><path class="q60rll86p"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:wine-bottle" /></template>
