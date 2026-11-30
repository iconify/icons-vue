<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r6y4l0x8h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r6y4l0x8h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:uptime-kuma-logo" /></template>
