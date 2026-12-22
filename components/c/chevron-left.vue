<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e1cx24cew.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e1cx24cew"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:chevron-left" /></template>
