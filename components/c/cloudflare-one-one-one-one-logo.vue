<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p5przmbgc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p5przmbgc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cloudflare-one-one-one-one-logo" /></template>
