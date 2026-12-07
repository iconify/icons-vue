<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i7rxaib9g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="i7rxaib9g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:rectangle-vertical-arrow-down-filled" /></template>
