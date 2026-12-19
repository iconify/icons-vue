<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l4773bbkh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l4773bbkh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:earth-cursor" /></template>
