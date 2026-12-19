<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/coecz54za.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="coecz54za"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-left-3-bold" /></template>
