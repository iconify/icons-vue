<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/sy_9w_bug.css';
import '../../css/t/tj-9e_bwm.css';
import '../../css/f/fw3pl1bdu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="sy_9w_bug"/><path class="tj-9e_bwm"/><path class="sy_9w_bug"/><path class="fw3pl1bdu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:magnet-duotone" /></template>
