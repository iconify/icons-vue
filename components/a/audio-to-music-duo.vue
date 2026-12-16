<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wc6ogfb3n.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/nqf6xabka.css';
import '../../css/v/vuenz7vex.css';
import '../../css/m/mgcpn2m7j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="secondary wc6ogfb3n"/><g class="dt0cm9dhy primary"><path class="nqf6xabka"/><path class="vuenz7vex"/><path class="mgcpn2m7j"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:audio-to-music-duo" /></template>
