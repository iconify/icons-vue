<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/ueukte7_g.css';
import '../../css/f/ftlzcs6gu.css';
import '../../css/q/qswgoe75v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ueukte7_g"/><path class="ueukte7_g"/><path class="ftlzcs6gu"/><path class="qswgoe75v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:box-duotone" /></template>
