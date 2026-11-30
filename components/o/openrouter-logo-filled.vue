<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yoi02q38r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yoi02q38r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:openrouter-logo-filled" /></template>
