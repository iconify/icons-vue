<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/luy3mwbwa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="luy3mwbwa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:code-climate-logo-filled" /></template>
