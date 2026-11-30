<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vip5y63oi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vip5y63oi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:jupyter-logo-filled" /></template>
