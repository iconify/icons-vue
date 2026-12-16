<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/e_2odb3jo.css';
import '../../css/h/h2k70yp9k.css';
import '../../css/s/s3gtnacfn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="e_2odb3jo"/><path class="h2k70yp9k wm-a"/><path class="s3gtnacfn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:volcano-duo" /></template>
