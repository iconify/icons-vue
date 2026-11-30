<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/y5gsydb2d.css';
import '../../css/b/bd4o-q5fz.css';
import '../../css/s/srjde3olc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="y5gsydb2d"/><path class="bd4o-q5fz"/><path class="srjde3olc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:folder-search" /></template>
