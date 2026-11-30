<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/s0o9h4r5r.css';
import '../../css/h/hwn-fnbmx.css';
import '../../css/s/s3y_x4w_e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="s0o9h4r5r"/><path class="hwn-fnbmx"/><path class="s3y_x4w_e"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:arrow-left-line" /></template>
