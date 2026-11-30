<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/h2-2dgnfu.css';
import '../../css/h/ht3fy73gj.css';
import '../../css/b/bp9c07rvs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="h2-2dgnfu"/><path class="ht3fy73gj"/><path class="bp9c07rvs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:separator-vertical" /></template>
