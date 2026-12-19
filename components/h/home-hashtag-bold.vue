<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/f/fw53nyb3p.css';
import '../../css/h/he885zw8m.css';
import '../../css/s/sdxnsprbk.css';
import '../../css/j/j25mbwbhq.css';
import '../../css/d/dfhmwyylg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="fw53nyb3p"/><path class="he885zw8m"/><path class="sdxnsprbk"/><path class="j25mbwbhq"/><path class="dfhmwyylg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:home-hashtag-bold" /></template>
