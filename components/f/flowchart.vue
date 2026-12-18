<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/uytmsvuun.css';
import '../../css/i/i8ledyb7r.css';
import '../../css/s/sbaoe9b7f.css';
import '../../css/w/wl-qrsz8v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="uytmsvuun"/><line x1="12" x2="12" y1="7" y2="9"/><path class="i8ledyb7r"/><line x1="12" x2="12" y1="15.5" y2="17"/><rect class="sbaoe9b7f"/><path class="wl-qrsz8v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:flowchart" /></template>
