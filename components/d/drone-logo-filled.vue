<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mt_yt1b1q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mt_yt1b1q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:drone-logo-filled" /></template>
