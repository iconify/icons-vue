<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ogu3y7a1k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ogu3y7a1k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:langgraph-logo-filled" /></template>
