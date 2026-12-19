<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/s/sanck2b1k.css';
import '../../css/t/teo9w1btd.css';
import '../../css/r/rvgxreb1s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="sanck2b1k"/><path class="teo9w1btd"/><path class="rvgxreb1s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ethereum-eth-bulk" /></template>
