<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hcy6nbc6c.css';
import '../../css/t/to9rd8bqg.css';
import '../../css/b/bwaen-n8p.css';
import '../../css/n/n2jl7abho.css';
import '../../css/m/m6p5zbc-c.css';
import '../../css/j/jxgns_app.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="hcy6nbc6c"/><path class="to9rd8bqg"/><path class="bwaen-n8p"/><path class="n2jl7abho"/><path class="m6p5zbc-c"/><path class="jxgns_app"/><path class="to9rd8bqg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:clipboard-paste-duotone" /></template>
