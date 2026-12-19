<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/n/n_2fwib2s.css';
import '../../css/u/u-omk4b_j.css';
import '../../css/i/ilm_jcpla.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="n_2fwib2s"/><path class="u-omk4b_j"/><path class="ilm_jcpla"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:status-bold" /></template>
