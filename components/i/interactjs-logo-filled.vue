<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/viddv6b0z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="viddv6b0z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:interactjs-logo-filled" /></template>
