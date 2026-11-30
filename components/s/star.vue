<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nbr9v7hpm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nbr9v7hpm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:star" /></template>
