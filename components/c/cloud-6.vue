<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bxlmxwbcr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bxlmxwbcr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:cloud-6" /></template>
