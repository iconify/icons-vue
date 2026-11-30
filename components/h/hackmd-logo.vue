<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g8f2334kz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g8f2334kz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hackmd-logo" /></template>
