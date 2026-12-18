<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/koqor8_sy.css';
import '../../css/s/so0cngbvg.css';
import '../../css/f/fleqv2p5v.css';
import '../../css/b/bj4xiebjz.css';
import '../../css/w/wvrrfbcki.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="koqor8_sy"/><rect class="so0cngbvg"/><path class="fleqv2p5v"/><circle class="bj4xiebjz"/><circle class="wvrrfbcki"/><line x1="10.25" x2="13.75" y1="13.5" y2="13.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:car-front" /></template>
