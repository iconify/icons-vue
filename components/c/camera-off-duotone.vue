<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pi_6gwcma.css';
import '../../css/t/tp561pbmx.css';
import '../../css/s/sxs-rfblv.css';
import '../../css/p/p1uo4pwjj.css';
import '../../css/a/azswvzbma.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="pi_6gwcma"/><path class="tp561pbmx"/><path class="sxs-rfblv"/><path class="p1uo4pwjj"/><path class="azswvzbma"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:camera-off-duotone" /></template>
