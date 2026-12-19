<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/dc5vknbtb.css';
import '../../css/q/qb5xm4-1x.css';
import '../../css/l/lk6c1cc5t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="dc5vknbtb"/><path class="qb5xm4-1x"/><path class="lk6c1cc5t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:wallet-2-bulk" /></template>
