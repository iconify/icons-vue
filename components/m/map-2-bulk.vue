<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/lop87pbtc.css';
import '../../css/k/km5c6270g.css';
import '../../css/l/lfuab06jh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="lop87pbtc"/><path class="km5c6270g"/><path class="lfuab06jh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:map-2-bulk" /></template>
