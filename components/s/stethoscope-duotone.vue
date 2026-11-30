<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/w/wtfu_pbcg.css';
import '../../css/j/jxj31by9m.css';
import '../../css/j/jjyz_2bvz.css';
import '../../css/i/ip_8_m38a.css';
import '../../css/x/x3_x6guoc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="wtfu_pbcg"/><path class="jxj31by9m"/><path class="jjyz_2bvz"/><path class="ip_8_m38a"/><path class="x3_x6guoc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:stethoscope-duotone" /></template>
