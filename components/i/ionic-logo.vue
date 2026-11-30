<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lknsyjben.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lknsyjben"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ionic-logo" /></template>
