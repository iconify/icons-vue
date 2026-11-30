<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wrjoz5jrz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wrjoz5jrz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:activity" /></template>
