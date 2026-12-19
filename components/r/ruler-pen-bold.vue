<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/hbxxt0xmq.css';
import '../../css/d/d4_b7e18q.css';
import '../../css/r/rqgptbcrh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="hbxxt0xmq"/><path class="d4_b7e18q"/><path class="rqgptbcrh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ruler-pen-bold" /></template>
