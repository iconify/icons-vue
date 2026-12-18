<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v9dpwobwb.css';
import '../../css/s/srtrwpbcp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v9dpwobwb"/><path class="srtrwpbcp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:filter-funnel-contrast" /></template>
