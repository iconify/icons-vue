<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zp43zb1wy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="primary zp43zb1wy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:huggingface-duotone" /></template>
