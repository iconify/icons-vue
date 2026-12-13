<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zgbsngblv.css';
import '../../css/x/xdl23sb0e.css';
import '../../css/k/kku6u2b9n.css';
import '../../css/s/sujg1pd8f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<defs><linearGradient id="SVGDusThd9j" x1="22.432" x2="128.562" y1="52.257" y2="113.531" gradientUnits="userSpaceOnUse"><stop offset="0" class="zgbsngblv"/><stop offset="1" class="xdl23sb0e"/></linearGradient></defs><path fill="url(#SVGDusThd9j)" class="kku6u2b9n"/><path fill="url(#SVGDusThd9j)" class="sujg1pd8f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:jellyfin" /></template>
