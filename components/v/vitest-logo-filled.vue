<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gtqjwfhmr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gtqjwfhmr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:vitest-logo-filled" /></template>
