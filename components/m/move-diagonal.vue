<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d2kvgvbvc.css';
import '../../css/d/dt1m-rtcn.css';
import '../../css/c/c6a944bqx.css';
import '../../css/c/c6tq-9bsc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="d2kvgvbvc"><path class="dt1m-rtcn"/><path class="c6a944bqx"/><path class="c6tq-9bsc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:move-diagonal" /></template>
