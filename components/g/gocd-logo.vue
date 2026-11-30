<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wera18bbc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wera18bbc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:gocd-logo" /></template>
