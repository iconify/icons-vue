<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/b3e9dlmbx.css';
import '../../css/m/mf08f0ioe.css';
import '../../css/m/m90fbdcul.css';
import '../../css/n/nw8sqkbnd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="b3e9dlmbx"/><path class="mf08f0ioe"/><path class="m90fbdcul"/><path class="nw8sqkbnd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:zodiac-aries-duotone" /></template>
