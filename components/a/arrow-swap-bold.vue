<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/incv4jj3t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="incv4jj3t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-swap-bold" /></template>
