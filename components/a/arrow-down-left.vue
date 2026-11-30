<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jg1q9umjc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jg1q9umjc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:arrow-down-left" /></template>
