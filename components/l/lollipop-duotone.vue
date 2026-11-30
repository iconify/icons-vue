<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/ik_uxnbab.css';
import '../../css/d/d-86gqbxp.css';
import '../../css/w/wl5c-abuf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ik_uxnbab"/><path class="ik_uxnbab"/><path class="d-86gqbxp"/><path class="wl5c-abuf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:lollipop-duotone" /></template>
