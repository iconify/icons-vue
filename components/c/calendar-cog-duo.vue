<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/l07u9e-dk.css';
import '../../css/r/rp1ck_beb.css';
import '../../css/w/w1g_w1bro.css';
import '../../css/e/e0u8ukhal.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="l07u9e-dk"/><path class="rp1ck_beb wm-a"/><path class="w1g_w1bro wm-a"/><path class="e0u8ukhal"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:calendar-cog-duo" /></template>
