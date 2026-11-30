<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/uo6auxt7p.css';
import '../../css/h/heq4a24pv.css';
import '../../css/v/vf2ew6hnf.css';
import '../../css/o/os_024-qa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="uo6auxt7p"/><path class="heq4a24pv"/><path class="vf2ew6hnf"/><path class="os_024-qa"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:chevrons-left-right-duotone" /></template>
