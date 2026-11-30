<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/s/s0n3i2bjr.css';
import '../../css/y/yv4uhyixz.css';
import '../../css/a/aewp4ws4z.css';
import '../../css/d/dw617o57z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="s0n3i2bjr"/><path class="yv4uhyixz"/><path class="aewp4ws4z"/><path class="dw617o57z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:globe-lock-duotone" /></template>
