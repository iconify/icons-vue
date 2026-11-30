<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nosdo6tto.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nosdo6tto"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:border-inside-horizontal-solid" /></template>
