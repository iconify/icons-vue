<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tnjlfzb7h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tnjlfzb7h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:scrimba-logo" /></template>
