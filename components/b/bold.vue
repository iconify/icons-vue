<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jusx4cpqf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jusx4cpqf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:bold" /></template>
