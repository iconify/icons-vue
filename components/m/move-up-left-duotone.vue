<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/f7uq3re1y.css';
import '../../css/c/ci8u9_cng.css';
import '../../css/f/fc7thebmg.css';
import '../../css/f/foskpiblu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="f7uq3re1y"/><path class="ci8u9_cng"/><path class="fc7thebmg"/><path class="foskpiblu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:move-up-left-duotone" /></template>
