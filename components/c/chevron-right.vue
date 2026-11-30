<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zlq4w4nlz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zlq4w4nlz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:chevron-right" /></template>
