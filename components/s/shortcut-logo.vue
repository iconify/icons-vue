<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/shtrqob8q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="shtrqob8q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:shortcut-logo" /></template>
