<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/m2r18pbyn.css';
import '../../css/u/uygnymbty.css';
import '../../css/e/eg6_9zb4h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="m2r18pbyn"/><path class="uygnymbty"/><path class="eg6_9zb4h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:siacoin-sc-bold" /></template>
