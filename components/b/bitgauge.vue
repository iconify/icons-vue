<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ijy3s8pjv.css';
import '../../css/s/sfckllbwf.css';
import '../../css/s/sfge0_byh.css';
import '../../css/v/vacu0bbtx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="ijy3s8pjv"/><path class="sfckllbwf"/><path class="sfge0_byh"/><path class="vacu0bbtx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:bitgauge" /></template>
