<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k5uukubfh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k5uukubfh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:google-gemini" /></template>
