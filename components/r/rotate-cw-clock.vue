<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/b_dv65b8k.css';
import '../../css/i/iqm4fdcqx.css';
import '../../css/h/hc4l-jbdt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="b_dv65b8k"/><path class="iqm4fdcqx"/><path class="hc4l-jbdt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rotate-cw-clock" /></template>
