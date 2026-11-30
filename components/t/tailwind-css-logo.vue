<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w-qyqv08f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w-qyqv08f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:tailwind-css-logo" /></template>
