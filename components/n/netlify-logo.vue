<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ynp3qgbgg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ynp3qgbgg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:netlify-logo" /></template>
