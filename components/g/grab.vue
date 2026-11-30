<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/g0y1fdd3b.css';
import '../../css/f/fbwoqnbig.css';
import '../../css/n/nmszdnbbz.css';
import '../../css/z/z8fss-bpf.css';
import '../../css/z/zdv-azbbz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="g0y1fdd3b"/><path class="fbwoqnbig"/><path class="nmszdnbbz"/><path class="z8fss-bpf"/><path class="zdv-azbbz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:grab" /></template>
