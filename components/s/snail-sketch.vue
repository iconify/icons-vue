<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/v/vadsp4h0s.css';
import '../../css/z/z07van32d.css';
import '../../css/k/k_m9oub7s.css';
import '../../css/l/lqeobcbek.css';
import '../../css/g/g6ezscumt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="vadsp4h0s"/><path class="wm-k z07van32d"/><path class="k_m9oub7s wm-a"/><path class="lqeobcbek wm-k"/><path class="g6ezscumt wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:snail-sketch" /></template>
