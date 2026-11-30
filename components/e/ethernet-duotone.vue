<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/l8sdc_guz.css';
import '../../css/r/r11a989ab.css';
import '../../css/j/jl_saxbou.css';
import '../../css/l/le0bfnbaj.css';
import '../../css/h/h-zdm_vuy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="l8sdc_guz"/><path class="r11a989ab"/><path class="jl_saxbou"/><path class="le0bfnbaj"/><path class="l8sdc_guz"/><path class="h-zdm_vuy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ethernet-duotone" /></template>
