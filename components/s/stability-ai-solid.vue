<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nsjam_blp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nsjam_blp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:stability-ai-solid" /></template>
