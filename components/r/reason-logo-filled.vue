<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f0u4pt31w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f0u4pt31w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:reason-logo-filled" /></template>
