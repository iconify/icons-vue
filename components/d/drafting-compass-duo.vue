<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/i7dz28mdy.css';
import '../../css/n/nk1p407jb.css';
import '../../css/w/wqy7dwbcx.css';
import '../../css/w/wdc3a-bbn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="i7dz28mdy wm-k"/><path class="nk1p407jb wm-k"/><path class="wm-k wqy7dwbcx"/><path class="wdc3a-bbn wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:drafting-compass-duo" /></template>
