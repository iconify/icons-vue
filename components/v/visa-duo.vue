<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vrgsn4ful.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/l4_lx-b_v.css';
import '../../css/x/xfes1nbly.css';
import '../../css/m/m1v07b1_r.css';
import '../../css/d/d484iqs6u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="secondary vrgsn4ful"/><g class="dt0cm9dhy primary"><path class="l4_lx-b_v"/><path class="xfes1nbly"/><path class="m1v07b1_r"/><path class="d484iqs6u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:visa-duo" /></template>
