<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q5xe8mb-y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q5xe8mb-y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-chevron-up-left-down-right" /></template>
