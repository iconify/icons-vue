<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/issidgbdg.css';
import '../../css/d/d33o124wz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="issidgbdg"/><path class="d33o124wz"/><line x1="10.5" x2="13.5" y1="4.75" y2="4.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:mobile-shop" /></template>
