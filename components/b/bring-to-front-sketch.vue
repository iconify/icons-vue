<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/f/fk3tqbems.css';
import '../../css/o/oy0vnab4e.css';
import '../../css/s/syf9s9bem.css';
import '../../css/x/xgc3ngqoz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="fk3tqbems"/><path class="oy0vnab4e wm-a"/><path class="syf9s9bem wm-k"/><path class="wm-a xgc3ngqoz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:bring-to-front-sketch" /></template>
