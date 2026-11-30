<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jm1kdjmor.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jm1kdjmor"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mistral-ai-logo-filled" /></template>
