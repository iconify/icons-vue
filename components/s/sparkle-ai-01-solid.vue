<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gy--j1kyh.css';
import '../../css/o/om8ew6g_s.css';
import '../../css/m/mfl_l-l0x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gy--j1kyh"/><path class="om8ew6g_s"/><path class="mfl_l-l0x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:sparkle-ai-01-solid" /></template>
