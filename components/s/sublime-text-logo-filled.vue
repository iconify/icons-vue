<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ndi3subhr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ndi3subhr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sublime-text-logo-filled" /></template>
