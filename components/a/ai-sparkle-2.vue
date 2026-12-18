<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rzewxbr-v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rzewxbr-v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:ai-sparkle-2" /></template>
