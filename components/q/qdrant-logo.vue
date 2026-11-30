<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ayehw8_jp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ayehw8_jp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:qdrant-logo" /></template>
