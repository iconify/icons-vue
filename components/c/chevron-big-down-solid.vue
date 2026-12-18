<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uiunbug3y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uiunbug3y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:chevron-big-down-solid" /></template>
