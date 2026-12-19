<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/g8bhmkb6p.css';
import '../../css/u/u_m1a9btp.css';
import '../../css/b/b4opcoitq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="g8bhmkb6p"/><path class="u_m1a9btp"/><path class="b4opcoitq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:repeate-one-bulk" /></template>
