<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/s/si1p-b0_j.css';
import '../../css/f/fhbl5kbmk.css';
import '../../css/u/uw5kuce7r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="si1p-b0_j"/><path class="fhbl5kbmk"/><path class="uw5kuce7r"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:margin-horizontal-duotone" /></template>
