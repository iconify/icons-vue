<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vk18oilwu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vk18oilwu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:cinema" /></template>
