<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tzu3lrbae.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tzu3lrbae"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:plane" /></template>
