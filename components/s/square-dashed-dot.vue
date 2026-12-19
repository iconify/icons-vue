<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kvb_y2bvd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kvb_y2bvd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-dashed-dot" /></template>
