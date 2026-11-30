<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oz0221b_o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oz0221b_o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:uptime-kuma-logo-filled" /></template>
