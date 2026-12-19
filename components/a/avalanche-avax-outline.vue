<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/i6apo745j.css';
import '../../css/y/yeyvx8bel.css';
import '../../css/m/muh2glplc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="i6apo745j"/><path class="yeyvx8bel"/><path class="muh2glplc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:avalanche-avax-outline" /></template>
