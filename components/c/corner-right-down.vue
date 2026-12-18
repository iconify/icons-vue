<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q32fc-b8r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q32fc-b8r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:corner-right-down" /></template>
