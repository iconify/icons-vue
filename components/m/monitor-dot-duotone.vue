<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vz7pu8bho.css';
import '../../css/s/s5eb9p0ha.css';
import '../../css/f/ffs26fbkv.css';
import '../../css/i/i8wovcdil.css';
import '../../css/g/gl3o38_gx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vz7pu8bho"/><path class="s5eb9p0ha"/><path class="ffs26fbkv"/><path class="i8wovcdil"/><path class="gl3o38_gx"/><path class="s5eb9p0ha"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:monitor-dot-duotone" /></template>
