<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zqp6qkbug.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zqp6qkbug"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:coderabbit-logo" /></template>
