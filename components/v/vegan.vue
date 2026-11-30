<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/kkmgl3b2d.css';
import '../../css/f/f7299m29s.css';
import '../../css/s/s7z5qybuj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="kkmgl3b2d"/><path class="f7299m29s"/><path class="s7z5qybuj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:vegan" /></template>
