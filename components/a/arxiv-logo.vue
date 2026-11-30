<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zx8afnj3q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zx8afnj3q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:arxiv-logo" /></template>
