<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pw_uv0bri.css';
import '../../css/f/fmma7fifq.css';
import '../../css/q/qvytntb8g.css';
import '../../css/m/m-t_dfbvg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="pw_uv0bri"/><path class="fmma7fifq"/><path class="qvytntb8g"/><path class="m-t_dfbvg"/><path class="pw_uv0bri"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:wine-duotone" /></template>
