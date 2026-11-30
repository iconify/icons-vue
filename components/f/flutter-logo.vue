<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/ccu6w1bme.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ccu6w1bme"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:flutter-logo" /></template>
