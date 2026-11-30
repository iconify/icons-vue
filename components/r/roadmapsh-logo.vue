<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yqdud5m_f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yqdud5m_f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:roadmapsh-logo" /></template>
