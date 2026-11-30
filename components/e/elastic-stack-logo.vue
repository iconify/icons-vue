<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s0j2qkbvc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s0j2qkbvc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:elastic-stack-logo" /></template>
