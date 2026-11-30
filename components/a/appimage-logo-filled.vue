<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zb7fi0ycp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zb7fi0ycp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:appimage-logo-filled" /></template>
