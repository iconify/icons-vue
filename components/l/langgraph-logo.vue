<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ax3hoi7_j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ax3hoi7_j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:langgraph-logo" /></template>
