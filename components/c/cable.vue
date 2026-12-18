<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/d2doikbky.css';
import '../../css/g/gl_vod26d.css';
import '../../css/l/lmpu0ek_m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="d2doikbky"/><rect class="gl_vod26d"/><path class="lmpu0ek_m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cable" /></template>
