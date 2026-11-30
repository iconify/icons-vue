<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ufg-kzatd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ufg-kzatd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ollama-logo" /></template>
