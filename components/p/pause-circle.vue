<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cdz7peboo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cdz7peboo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:pause-circle" /></template>
