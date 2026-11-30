<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w51r39x6j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w51r39x6j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:swagger-logo" /></template>
