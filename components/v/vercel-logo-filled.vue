<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k-qy5pb8m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k-qy5pb8m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:vercel-logo-filled" /></template>
