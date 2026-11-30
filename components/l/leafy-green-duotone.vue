<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tq4d-5bsg.css';
import '../../css/a/a9dg4-bzk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="tq4d-5bsg"/><path class="tq4d-5bsg"/><path class="a9dg4-bzk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:leafy-green-duotone" /></template>
