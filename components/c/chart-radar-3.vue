<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wi_b7xu5d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wi_b7xu5d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-radar-3" /></template>
