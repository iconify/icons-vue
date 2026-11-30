<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/h01re3bap.css';
import '../../css/d/dxymttntu.css';
import '../../css/f/fwgmdib4c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="h01re3bap"/><path class="dxymttntu"/><path class="h01re3bap"/><path class="dxymttntu"/><path class="fwgmdib4c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:align-horizontal-justify-start-duotone" /></template>
