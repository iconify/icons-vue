<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/lxyc36bvn.css';
import '../../css/i/ijgoqwvgd.css';
import '../../css/j/jr9y43tla.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="lxyc36bvn"/><path class="ijgoqwvgd"/><path class="jr9y43tla"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:presention-chart-bold" /></template>
