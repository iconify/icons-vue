<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/k/kfxz1y15u.css';
import '../../css/d/dt3-1ac_g.css';
import '../../css/m/mby9ktkvt.css';
import '../../css/j/j3_5ebcny.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="kfxz1y15u"/><path class="dt3-1ac_g wm-k"/><path class="mby9ktkvt wm-a"/><path class="j3_5ebcny wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:spray-can-sketch" /></template>
