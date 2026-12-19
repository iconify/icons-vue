<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/x/xws5h1bsj.css';
import '../../css/x/x1vobd46n.css';
import '../../css/r/r4j_ydx3f.css';
import '../../css/i/iy8egnzws.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="xws5h1bsj"/><path class="x1vobd46n"/><path class="r4j_ydx3f"/><path class="iy8egnzws"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:like-dislike" /></template>
