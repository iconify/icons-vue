<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dzqp9qbun.css';
import '../../css/f/fvp0h1bsk.css';
import '../../css/m/miknsv_yb.css';
import '../../css/r/ribztnbaj.css';
import '../../css/u/uo0rbsb3s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="dzqp9qbun"/><path class="fvp0h1bsk wm-s"/><path class="miknsv_yb wm-s"/><path class="ribztnbaj"/><path class="uo0rbsb3s wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:camera-plus-duo" /></template>
