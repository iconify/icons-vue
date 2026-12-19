<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/in1dviszv.css';
import '../../css/g/gy9uc8bmc.css';
import '../../css/v/v1xnorboh.css';
import '../../css/e/e0u20ybde.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="in1dviszv"><path class="gy9uc8bmc"/><path class="v1xnorboh"/><path class="e0u20ybde"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:solana-sol-twotone" /></template>
