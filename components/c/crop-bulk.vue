<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/lbwdonyff.css';
import '../../css/j/jo1i-vb5s.css';
import '../../css/f/fmf6yybho.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="lbwdonyff"/><path class="jo1i-vb5s"/><path class="fmf6yybho"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:crop-bulk" /></template>
