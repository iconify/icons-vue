<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/w5ap5_2mc.css';
import '../../css/r/rqk6dgk1s.css';
import '../../css/g/g1xo98bpv.css';
import '../../css/d/dxon-mtqm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="w5ap5_2mc"/><path class="rqk6dgk1s"/><path class="g1xo98bpv"/><path class="dxon-mtqm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:move-up-duotone" /></template>
