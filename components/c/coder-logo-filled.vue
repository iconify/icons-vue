<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lloy_6xpt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lloy_6xpt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:coder-logo-filled" /></template>
