<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/y/ypykr48yq.css';
import '../../css/d/d5t4g0b0x.css';
import '../../css/e/eabgzzhbl.css';
import '../../css/w/wzbtc512b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="ypykr48yq"/><path class="d5t4g0b0x"/><path class="eabgzzhbl"/><path class="wzbtc512b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:radius-duotone" /></template>
