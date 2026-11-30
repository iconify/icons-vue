<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s6rdtcb8x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s6rdtcb8x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ts-node-logo-filled" /></template>
