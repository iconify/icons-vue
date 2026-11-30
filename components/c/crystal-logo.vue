<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c7tap1twv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c7tap1twv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:crystal-logo" /></template>
