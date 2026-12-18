<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f6n0k6bif.css';
import '../../css/y/yd5prybti.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f6n0k6bif"/><line x1="10.25" x2="14.5" y1="13.75" y2="9.5"/><path class="yd5prybti"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:send-lock" /></template>
