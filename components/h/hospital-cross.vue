<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f-czhzbio.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f-czhzbio"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:hospital-cross" /></template>
