<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t-ngo01af.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t-ngo01af"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:app-window-mac-x" /></template>
