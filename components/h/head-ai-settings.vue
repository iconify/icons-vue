<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/ss4lvy87a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ss4lvy87a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:head-ai-settings" /></template>
