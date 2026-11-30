<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/ribav2bel.css';
import '../../css/n/naitytb1m.css';
import '../../css/v/vtt_9-b1s.css';
import '../../css/n/nark22gnf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ribav2bel"/><path class="naitytb1m"/><path class="vtt_9-b1s"/><path class="nark22gnf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:graduation-cap-filled" /></template>
