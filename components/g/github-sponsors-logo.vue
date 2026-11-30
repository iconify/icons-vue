<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y5y3xsbll.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y5y3xsbll"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:github-sponsors-logo" /></template>
