<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jix6z4s7e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jix6z4s7e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:plausible-analytics-logo" /></template>
