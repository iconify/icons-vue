<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/u/uk7d54b5x.css';
import '../../css/u/u8f3ykb1y.css';
import '../../css/p/pq_1_zhye.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="uk7d54b5x"/><path class="u8f3ykb1y"/><path class="pq_1_zhye"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:note-square-bold" /></template>
