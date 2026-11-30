<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/cid3l-brg.css';
import '../../css/d/d2_4wgbgv.css';
import '../../css/r/rr4sdmw-m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVG9mSv6yxk" width="36" height="36" x="-12" y="-12" maskUnits="userSpaceOnUse"><rect class="cid3l-brg"/><path transform="matrix(.62 0 0 .62 2.28 2.28)" class="d2_4wgbgv"/></mask><rect mask="url(#SVG9mSv6yxk)" class="rr4sdmw-m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:window-close-filled" /></template>
