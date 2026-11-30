<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i7p6-6hvy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i7p6-6hvy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ansible-logo" /></template>
