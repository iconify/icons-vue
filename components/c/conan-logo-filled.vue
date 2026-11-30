<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d5_wob2bt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d5_wob2bt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:conan-logo-filled" /></template>
