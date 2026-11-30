<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kfw_do0dh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kfw_do0dh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:sign-gemini" /></template>
