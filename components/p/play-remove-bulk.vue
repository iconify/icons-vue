<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/dm7cc29ov.css';
import '../../css/r/rzssnlc-y.css';
import '../../css/d/dg20agbgg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="dm7cc29ov"/><path class="rzssnlc-y"/><path class="dg20agbgg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:play-remove-bulk" /></template>
