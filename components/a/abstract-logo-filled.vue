<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gor7bgwpy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gor7bgwpy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:abstract-logo-filled" /></template>
