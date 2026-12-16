<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/ribztnbaj.css';
import '../../css/u/uo0rbsb3s.css';
import '../../css/m/miknsv_yb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ribztnbaj"/><path class="uo0rbsb3s wm-a"/><path class="miknsv_yb wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:camera-plus" /></template>
