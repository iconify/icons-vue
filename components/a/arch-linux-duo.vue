<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kp4c206zv.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/f1ojpstto.css';
import '../../css/l/l33lwybrc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kp4c206zv secondary"/><g class="dt0cm9dhy primary"><path class="f1ojpstto"/><path class="l33lwybrc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:arch-linux-duo" /></template>
