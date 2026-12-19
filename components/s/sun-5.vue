<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ek0iome9j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ek0iome9j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sun-5" /></template>
