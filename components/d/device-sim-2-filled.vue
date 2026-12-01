<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s8vgaab8e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s8vgaab8e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:device-sim-2-filled" /></template>
