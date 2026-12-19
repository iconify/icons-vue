<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dlktnjx2x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dlktnjx2x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-gantt-no-axes" /></template>
