<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yvz8z9bme.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yvz8z9bme"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:pinterest" /></template>
