<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fv9v8_w8f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fv9v8_w8f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:hands-folded" /></template>
