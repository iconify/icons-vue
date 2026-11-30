<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/p1w4uvj5m.css';
import '../../css/o/ouojyg6nt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="p1w4uvj5m"/><path class="p1w4uvj5m"/><path class="ouojyg6nt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:map-pin-check-inside-duotone" /></template>
