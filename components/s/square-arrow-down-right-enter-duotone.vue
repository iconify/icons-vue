<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/m5-kp_pgo.css';
import '../../css/p/pfaqvkwgv.css';
import '../../css/t/tns1-ur3v.css';
import '../../css/j/jyvpxvbqu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="m5-kp_pgo"/><path class="pfaqvkwgv"/><path class="tns1-ur3v"/><path class="jyvpxvbqu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:square-arrow-down-right-enter-duotone" /></template>
