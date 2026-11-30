<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/j8_7_znbm.css';
import '../../css/z/z5_pulbqu.css';
import '../../css/w/wneoubc6n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="j8_7_znbm"/><path class="z5_pulbqu"/><path class="wneoubc6n"/><path class="j8_7_znbm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:tv-play-duotone" /></template>
