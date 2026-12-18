<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/frk_fo64u.css';
import '../../css/g/g-e-w8hgp.css';
import '../../css/c/cecuvlomy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="frk_fo64u"/><path class="g-e-w8hgp"/><line x1="14.5" x2="14.5" y1="7.5" y2="18"/><path class="cecuvlomy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bookend" /></template>
