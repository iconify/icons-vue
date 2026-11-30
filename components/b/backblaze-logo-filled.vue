<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e3h3y1bgz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e3h3y1bgz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:backblaze-logo-filled" /></template>
