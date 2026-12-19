<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/h5y681grg.css';
import '../../css/k/k1-r6wpkh.css';
import '../../css/x/xhlexxb8m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="h5y681grg"/><path class="k1-r6wpkh"/><path class="xhlexxb8m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:brifecase-tick-bold" /></template>
