<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r8-k73f0b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r8-k73f0b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:3-circles-network" /></template>
