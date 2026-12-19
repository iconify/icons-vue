<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/rd5dwbzng.css';
import '../../css/s/ssw9nzxti.css';
import '../../css/a/a0biq5bfq.css';
import '../../css/u/u6o8hfbis.css';
import '../../css/n/nmvx1f2pq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="rd5dwbzng"/><path class="ssw9nzxti"/><path class="a0biq5bfq"/><path class="u6o8hfbis"/><path class="nmvx1f2pq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:building-4-bulk" /></template>
