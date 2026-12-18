<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ouri6hbwu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ouri6hbwu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:chevron-big-up-solid" /></template>
