<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gx1pj4l5p.css';
import '../../css/g/ghsq5vmpa.css';
import '../../css/r/r-ltuebsr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="gx1pj4l5p"/><line x1="7.5" x2="11.5" y1="12.5" y2="12.5"/><circle class="ghsq5vmpa"/><path class="r-ltuebsr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:mobile-router" /></template>
