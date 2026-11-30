<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/v/vu7zgc8gt.css';
import '../../css/p/pcklzm9pk.css';
import '../../css/y/yppf1sb7c.css';
import '../../css/r/rmha662jo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="vu7zgc8gt"/><path class="pcklzm9pk"/><path class="yppf1sb7c"/><path class="rmha662jo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:music-notes-duotone" /></template>
