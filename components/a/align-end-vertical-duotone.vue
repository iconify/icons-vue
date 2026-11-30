<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/r-_3m1bwc.css';
import '../../css/o/oi0esej3i.css';
import '../../css/l/lcjryzm1i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="r-_3m1bwc"/><path class="oi0esej3i"/><path class="r-_3m1bwc"/><path class="oi0esej3i"/><path class="lcjryzm1i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:align-end-vertical-duotone" /></template>
