<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ade9k6ceg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ade9k6ceg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:inkdrop-logo" /></template>
