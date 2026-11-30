<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/xds9fdcqb.css';
import '../../css/l/l41sk1e0b.css';
import '../../css/r/r5bwywbrr.css';
import '../../css/u/uzb9d0bxe.css';
import '../../css/o/oz62puhki.css';
import '../../css/s/sxs-rfblv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="xds9fdcqb"/><path class="l41sk1e0b"/><path class="r5bwywbrr"/><path class="xds9fdcqb"/><path class="uzb9d0bxe"/><path class="l41sk1e0b"/><path class="oz62puhki"/><path class="sxs-rfblv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:server-off-duotone" /></template>
