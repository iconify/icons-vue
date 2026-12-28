<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e8yv5n4cm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e8yv5n4cm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:cursor-arrow" /></template>
