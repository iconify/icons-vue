<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/wz2_wbbgo.css';
import '../../css/b/bg2tygroc.css';
import '../../css/y/y6e3kecwn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="wz2_wbbgo"/><path class="bg2tygroc"/><path class="y6e3kecwn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:bluetooth-searching" /></template>
