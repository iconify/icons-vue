<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/ki8a-9boc.css';
import '../../css/i/izui2actp.css';
import '../../css/n/nf4disq_m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ki8a-9boc"/><path class="izui2actp"/><path class="nf4disq_m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cloudy-night-filled" /></template>
