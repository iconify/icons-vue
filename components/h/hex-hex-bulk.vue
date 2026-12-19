<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/p/p5l4bky5d.css';
import '../../css/t/txvzdv1jj.css';
import '../../css/d/dhiqesbiy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="p5l4bky5d"/><path class="txvzdv1jj"/><path class="dhiqesbiy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:hex-hex-bulk" /></template>
