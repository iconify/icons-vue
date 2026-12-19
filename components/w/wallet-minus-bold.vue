<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/cwxvntbmd.css';
import '../../css/c/ckgyrccsq.css';
import '../../css/e/ebzqidc3s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="cwxvntbmd"/><path class="ckgyrccsq"/><path class="ebzqidc3s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:wallet-minus-bold" /></template>
