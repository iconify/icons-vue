<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/ff7a74brm.css';
import '../../css/m/m-axgf3zk.css';
import '../../css/l/l9tv2muxb.css';
import '../../css/y/ykqnlnbbe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ff7a74brm"/><path class="m-axgf3zk wm-a"/><path class="l9tv2muxb"/><path class="wm-a ykqnlnbbe"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:calendar-fold-duo" /></template>
