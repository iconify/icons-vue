<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/mpl46bcjr.css';
import '../../css/i/iphwh6h1s.css';
import '../../css/n/n5k6rnmnw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="mpl46bcjr"/><path class="iphwh6h1s"/><path class="n5k6rnmnw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:more-horizontal" /></template>
