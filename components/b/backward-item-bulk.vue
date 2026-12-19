<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/rs3tgdbjo.css';
import '../../css/m/mu47y1bqu.css';
import '../../css/p/p1e-r2bza.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="rs3tgdbjo"/><path class="mu47y1bqu"/><path class="p1e-r2bza"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:backward-item-bulk" /></template>
