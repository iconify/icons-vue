<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qkyfnnbsc.css';
import '../../css/l/l2bljsbmn.css';
import '../../css/l/lvevlgg7k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="qkyfnnbsc"/><path class="qkyfnnbsc"/><path class="l2bljsbmn"/><path class="lvevlgg7k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:proportions-duotone" /></template>
