<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mps8v10wo.css';
import '../../css/q/qok2qh3pi.css';
import '../../css/v/vav068b8b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="mps8v10wo"/><path class="qok2qh3pi"/><line x1="6" x2="18" y1="16.5" y2="16.5"/><circle class="vav068b8b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:video-player" /></template>
