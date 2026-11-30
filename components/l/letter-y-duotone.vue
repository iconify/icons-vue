<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/rx_fmrb1d.css';
import '../../css/k/kl9jlxbqp.css';
import '../../css/a/a6tpycbpp.css';
import '../../css/b/bxgn21bls.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="rx_fmrb1d"/><path class="kl9jlxbqp"/><path class="a6tpycbpp"/><path class="bxgn21bls"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:letter-y-duotone" /></template>
