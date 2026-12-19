<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/b/bxnrejcyt.css';
import '../../css/b/b_ei6zb_z.css';
import '../../css/e/ea8_x_f2x.css';
import '../../css/m/m9koymp5j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="bxnrejcyt"/><path class="b_ei6zb_z"/><path class="ea8_x_f2x"/><path class="m9koymp5j"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:notification-status-bulk" /></template>
