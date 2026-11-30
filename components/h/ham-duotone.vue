<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/s8p81xbyd.css';
import '../../css/d/dhy5bs5ug.css';
import '../../css/p/pt3-op2zr.css';
import '../../css/k/ko5hodt_t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="s8p81xbyd"/><path class="dhy5bs5ug"/><path class="s8p81xbyd"/><path class="pt3-op2zr"/><path class="ko5hodt_t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ham-duotone" /></template>
