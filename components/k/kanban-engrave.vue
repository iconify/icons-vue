<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/n/nkxchqbvv.css';
import '../../css/k/ks0dt3bgw.css';
import '../../css/i/idx6q81pu.css';
import '../../css/y/yhtrmpbor.css';
import '../../css/h/ha0uxomua.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="nkxchqbvv wm-shadow"/><path class="ks0dt3bgw wm-k"/><path class="idx6q81pu wm-a"/><path class="wm-k yhtrmpbor"/><path class="ha0uxomua wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:kanban-engrave" /></template>
