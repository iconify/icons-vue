<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pno-gxlxi.css';
import '../../css/s/slcr1fbxk.css';
import '../../css/s/sco0x0xkr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="pno-gxlxi"><rect class="slcr1fbxk"/><path class="sco0x0xkr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:google-dataproc-logo-duotone" /></template>
