<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rjt3spv4k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rjt3spv4k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:service-monitoring-status" /></template>
