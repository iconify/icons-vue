<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/z1gfwxbzs.css';
import '../../css/u/u9gt4zbtb.css';
import '../../css/s/sqfdws_dg.css';
import '../../css/g/g6454d32t.css';
import '../../css/t/tv-oss_in.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="z1gfwxbzs"/><path class="u9gt4zbtb"/><path class="sqfdws_dg"/><path class="u9gt4zbtb"/><path class="g6454d32t"/><path class="tv-oss_in"/><path class="sqfdws_dg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:image-play-duotone" /></template>
