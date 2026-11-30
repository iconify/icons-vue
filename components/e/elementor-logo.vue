<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/niikajbhq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="niikajbhq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:elementor-logo" /></template>
