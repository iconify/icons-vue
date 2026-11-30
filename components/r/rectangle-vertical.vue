<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wl8jz2-2z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wl8jz2-2z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rectangle-vertical" /></template>
