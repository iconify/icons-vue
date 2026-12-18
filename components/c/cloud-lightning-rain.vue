<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qcgcyleov.css';
import '../../css/v/vfymp0u_c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qcgcyleov"/><path class="vfymp0u_c"/><line x1="7.25" x2="6.25" y1="17.5" y2="20.5"/><line x1="17.75" x2="16.75" y1="17.5" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cloud-lightning-rain" /></template>
