<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kj1db8boe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kj1db8boe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:arrow-big-left" /></template>
