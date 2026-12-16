<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oamvb72lc.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bwmnwwblc.css';
import '../../css/l/lk3r0dbna.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oamvb72lc secondary"/><g class="dt0cm9dhy primary"><path class="bwmnwwblc"/><path class="lk3r0dbna"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:reduce-motion-duo" /></template>
