<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dsmtzib0v.css';
import '../../css/o/ogze2h14d.css';
import '../../css/j/jftc9fpkx.css';
import '../../css/w/wlk7cymyb.css';
import '../../css/y/yh3pvrblm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="dsmtzib0v"/><path class="ogze2h14d"/><path class="jftc9fpkx"/><path class="wlk7cymyb"/><path class="yh3pvrblm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:group-filled" /></template>
