<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zxl45ob-s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zxl45ob-s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:arrow-right" /></template>
