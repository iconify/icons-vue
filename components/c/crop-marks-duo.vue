<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c-jxl690u.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/sg94m55cx.css';
import '../../css/g/g3b_g53zp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c-jxl690u secondary"/><g class="dt0cm9dhy primary"><path class="sg94m55cx"/><path class="g3b_g53zp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:crop-marks-duo" /></template>
