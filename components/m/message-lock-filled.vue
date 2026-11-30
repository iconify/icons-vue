<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/a6qq6fb2l.css';
import '../../css/u/u6p5dac2h.css';
import '../../css/c/clc9znbsj.css';
import '../../css/e/eu8vrib5p.css';
import '../../css/w/wslrsl6lx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="a6qq6fb2l"/><path class="u6p5dac2h"/><path class="clc9znbsj"/><path class="eu8vrib5p"/><path class="wslrsl6lx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:message-lock-filled" /></template>
