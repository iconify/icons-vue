<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w5-phs8bq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w5-phs8bq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:gradio-logo" /></template>
