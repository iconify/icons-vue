<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/kwxigrrhn.css';
import '../../css/t/t80m7ybvg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="kwxigrrhn"/><path class="t80m7ybvg"/><path class="kwxigrrhn"/><path class="t80m7ybvg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:stretch-vertical-duotone" /></template>
