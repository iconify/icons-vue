<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/a14rjhbhb.css';
import '../../css/p/pa_4e3bgz.css';
import '../../css/m/mcy1d9ynx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="a14rjhbhb"/><path class="pa_4e3bgz"/><path class="mcy1d9ynx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:square-dashed-bottom" /></template>
