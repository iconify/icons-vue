<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/f/fqfo3z1lb.css';
import '../../css/g/geugj_h2x.css';
import '../../css/p/pbiw2nbdr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="fqfo3z1lb"/><path class="geugj_h2x"/><path class="pbiw2nbdr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:direct-inbox-bold" /></template>
