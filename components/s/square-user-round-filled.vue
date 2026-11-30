<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/t/tm3xyg12m.css';
import '../../css/c/cczgbw_mc.css';
import '../../css/m/m0w9ellyr.css';
import '../../css/i/irrffbcbq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGuooTodxr" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="tm3xyg12m"/><path class="cczgbw_mc"/></mask><g mask="url(#SVGuooTodxr)"><path class="m0w9ellyr"/><path class="irrffbcbq"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:square-user-round-filled" /></template>
