<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h6zmz0b8k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h6zmz0b8k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:chevron-up-solid" /></template>
