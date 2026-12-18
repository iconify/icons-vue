<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xe6tflb3h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xe6tflb3h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:thumb-reaction-like-solid" /></template>
