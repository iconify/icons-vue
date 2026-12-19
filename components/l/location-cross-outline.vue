<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/u/u10os4xvk.css';
import '../../css/y/yrv0kub9n.css';
import '../../css/a/a036yac0p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="u10os4xvk"/><path class="yrv0kub9n"/><path class="a036yac0p"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:location-cross-outline" /></template>
