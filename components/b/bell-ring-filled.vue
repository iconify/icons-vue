<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jjom58bni.css';
import '../../css/l/liggaibee.css';
import '../../css/c/cya2h9bxi.css';
import '../../css/v/ves6qf3ie.css';
import '../../css/z/z4b0lsl8g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jjom58bni"/><path class="liggaibee"/><path class="cya2h9bxi"/><path class="ves6qf3ie"/><path class="z4b0lsl8g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:bell-ring-filled" /></template>
