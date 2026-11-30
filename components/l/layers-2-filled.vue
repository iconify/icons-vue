<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/m85gjobke.css';
import '../../css/g/gq3xg2btq.css';
import '../../css/m/m62jd9vdd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="m85gjobke"/><path class="gq3xg2btq"/><path class="m62jd9vdd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:layers-2-filled" /></template>
