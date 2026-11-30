<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/wsc0kdb9y.css';
import '../../css/v/v2_g7vh0j.css';
import '../../css/c/c3-0pdudf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="wsc0kdb9y"/><path class="v2_g7vh0j"/><path class="c3-0pdudf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:zodiac-pisces" /></template>
