<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/aw81aox5p.css';
import '../../css/h/hjy38ybrz.css';
import '../../css/h/htns4vbzb.css';
import '../../css/u/ujrfzwbqo.css';
import '../../css/f/fvg40cbcb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="aw81aox5p"/><path class="hjy38ybrz wm-a"/><path class="htns4vbzb wm-s"/><path class="ujrfzwbqo wm-s"/><circle class="fvg40cbcb wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:christmas-candle" /></template>
