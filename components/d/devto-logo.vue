<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vrbl9wbgu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vrbl9wbgu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:devto-logo" /></template>
