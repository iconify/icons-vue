<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/g/g5_mh2foo.css';
import '../../css/u/uxko0ibmv.css';
import '../../css/h/h054lbbok.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="g5_mh2foo"/><path class="uxko0ibmv"/><path class="h054lbbok"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ice-cream-bowl-duotone" /></template>
