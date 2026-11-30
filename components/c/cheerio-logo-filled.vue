<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mwk_w4nny.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mwk_w4nny"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cheerio-logo-filled" /></template>
