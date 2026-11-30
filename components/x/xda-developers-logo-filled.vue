<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/va1g_ebkm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="va1g_ebkm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:xda-developers-logo-filled" /></template>
