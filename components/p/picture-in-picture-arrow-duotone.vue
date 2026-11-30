<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/t/ty5g8sb5v.css';
import '../../css/y/y2ss8f8hr.css';
import '../../css/p/p_rhvsitm.css';
import '../../css/r/rwtelcbiy.css';
import '../../css/x/xbpvh2b_f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="ty5g8sb5v"/><path class="y2ss8f8hr"/><path class="p_rhvsitm"/><path class="rwtelcbiy"/><path class="xbpvh2b_f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:picture-in-picture-arrow-duotone" /></template>
