<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vkk9znb8e.css';
import '../../css/h/hjkp8vjuf.css';
import '../../css/u/uragy736b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vkk9znb8e"/><path class="hjkp8vjuf"/><path class="uragy736b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:circle-check-big-duotone" /></template>
