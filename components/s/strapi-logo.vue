<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e9pc3w1oq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e9pc3w1oq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:strapi-logo" /></template>
