<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p8sygeqng.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p8sygeqng"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:sparkle" /></template>
