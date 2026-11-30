<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z5dzw5cvz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z5dzw5cvz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:electron-fiddle-logo" /></template>
