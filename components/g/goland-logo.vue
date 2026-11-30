<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/og_t21b4q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="og_t21b4q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:goland-logo" /></template>
