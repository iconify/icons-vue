<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mu3ai534r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mu3ai534r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:corner-down-left" /></template>
