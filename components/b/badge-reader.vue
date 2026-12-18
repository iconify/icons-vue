<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i3u9yvb5d.css';
import '../../css/n/nzhrrbbjk.css';
import '../../css/h/heb8x4bqh.css';
import '../../css/h/h72x7lbiw.css';
import '../../css/j/jy1mgn2la.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="i3u9yvb5d"/><circle class="nzhrrbbjk"/><path class="heb8x4bqh"/><rect class="h72x7lbiw"/><line x1="5.25" x2="7.75" y1="9.5" y2="9.5"/><circle class="jy1mgn2la"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:badge-reader" /></template>
