<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kr1aibcxe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kr1aibcxe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:claude-logo" /></template>
