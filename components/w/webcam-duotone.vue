<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vmk7neyay.css';
import '../../css/g/g-kmxqb-l.css';
import '../../css/u/uadefenvd.css';
import '../../css/o/onqhcnh3x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vmk7neyay"/><path class="vmk7neyay"/><path class="g-kmxqb-l"/><path class="uadefenvd"/><path class="onqhcnh3x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:webcam-duotone" /></template>
