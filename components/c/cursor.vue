<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q9_05oblb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q9_05oblb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:cursor" /></template>
