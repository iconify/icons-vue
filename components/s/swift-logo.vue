<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ng4-k-b_r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ng4-k-b_r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:swift-logo" /></template>
