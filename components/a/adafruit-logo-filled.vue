<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q1x8xmblm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q1x8xmblm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:adafruit-logo-filled" /></template>
