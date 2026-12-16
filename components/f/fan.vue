<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/gsd7ohb0j.css';
import '../../css/d/dskzh0gnv.css';
import '../../css/d/d5fu2qk-v.css';
import '../../css/q/qv12zha3y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><circle class="gsd7ohb0j wm-k"/><path class="dskzh0gnv wm-k"/><path class="d5fu2qk-v wm-a"/><circle class="qv12zha3y wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:fan" /></template>
