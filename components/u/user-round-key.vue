<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/j83a9lb2s.css';
import '../../css/l/lpjnsbbun.css';
import '../../css/u/uqsj29fxj.css';
import '../../css/j/jftc9fpkx.css';
import '../../css/d/d5t4g0b0x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="j83a9lb2s"/><path class="lpjnsbbun"/><path class="uqsj29fxj"/><path class="jftc9fpkx"/><path class="d5t4g0b0x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:user-round-key" /></template>
