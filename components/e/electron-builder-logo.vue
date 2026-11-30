<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ka2ibypcb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ka2ibypcb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:electron-builder-logo" /></template>
