<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/w_w-chmtz.css';
import '../../css/r/rf9p1tfnt.css';
import '../../css/x/x-d3d5b2l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="w_w-chmtz"/><path class="rf9p1tfnt"/><path class="x-d3d5b2l"/><path class="w_w-chmtz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:moon-star-duotone" /></template>
