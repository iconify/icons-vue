<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/zybis2bck.css';
import '../../css/r/ra3chl2vc.css';
import '../../css/w/wh9h-ni1y.css';
import '../../css/j/j0rl-mb3h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="zybis2bck"/><path class="ra3chl2vc"/><path class="wh9h-ni1y"/><path class="j0rl-mb3h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hourglass" /></template>
