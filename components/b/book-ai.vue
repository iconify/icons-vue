<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ksyr18bfh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ksyr18bfh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:book-ai" /></template>
