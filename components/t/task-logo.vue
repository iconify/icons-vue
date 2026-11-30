<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g4e0xz20z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g4e0xz20z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:task-logo" /></template>
