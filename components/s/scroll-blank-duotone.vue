<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/kz2x_s09r.css';
import '../../css/y/yhiyh9ahx.css';
import '../../css/v/v7cxl3zwh.css';
import '../../css/e/ehw9fwbut.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="kz2x_s09r"/><path class="yhiyh9ahx"/><path class="v7cxl3zwh"/><path class="ehw9fwbut"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:scroll-blank-duotone" /></template>
