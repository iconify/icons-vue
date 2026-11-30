<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mjpznjbuf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mjpznjbuf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:tldraw-logo-filled" /></template>
