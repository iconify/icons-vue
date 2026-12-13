<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tv3xr3btm.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qtudatdba.css';
import '../../css/a/a8ik5805b.css';
import '../../css/q/qb6x5duor.css';
import '../../css/f/fshr-fels.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="secondary tv3xr3btm"/><g class="dt0cm9dhy primary"><path class="qtudatdba"/><path class="a8ik5805b"/><path class="qb6x5duor"/><path class="fshr-fels"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:android-duo" /></template>
