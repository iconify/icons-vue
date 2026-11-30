<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/rhoxld16y.css';
import '../../css/c/ct1bxcbac.css';
import '../../css/e/edg0x3nuq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="rhoxld16y"/><path class="ct1bxcbac"/><path class="edg0x3nuq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:move-diagonal-2" /></template>
