<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c679m8bqh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c679m8bqh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:lazyvim-logo" /></template>
