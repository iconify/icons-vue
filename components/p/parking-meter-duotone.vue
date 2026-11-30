<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/cog8ftb_g.css';
import '../../css/h/ho6ft7bqz.css';
import '../../css/r/rrzohjbez.css';
import '../../css/l/lr02_ebwb.css';
import '../../css/p/pjhp_mbfh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="cog8ftb_g"/><path class="ho6ft7bqz"/><path class="rrzohjbez"/><path class="lr02_ebwb"/><path class="cog8ftb_g"/><path class="pjhp_mbfh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:parking-meter-duotone" /></template>
