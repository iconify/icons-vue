<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/z/zpqeanbke.css';
import '../../css/q/qglsdwbfm.css';
import '../../css/d/d1rrxjb6g.css';
import '../../css/q/q5zki7buu.css';
import '../../css/y/yppf1sb7c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="zpqeanbke"/><path class="qglsdwbfm"/><path class="d1rrxjb6g"/><path class="q5zki7buu"/><path class="yppf1sb7c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:playlist-duotone" /></template>
