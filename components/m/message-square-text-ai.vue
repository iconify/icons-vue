<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i0qvr4duz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i0qvr4duz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-square-text-ai" /></template>
