<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pno-gxlxi.css';
import '../../css/s/slcr1fbxk.css';
import '../../css/t/t0p7z8b8q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="pno-gxlxi"><rect class="slcr1fbxk"/><path class="t0p7z8b8q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:caddy-logo-duotone" /></template>
