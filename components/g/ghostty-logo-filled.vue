<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cp7atgb7e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cp7atgb7e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ghostty-logo-filled" /></template>
