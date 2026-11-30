<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/arba93w8h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="arba93w8h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:qdrant-logo-filled" /></template>
