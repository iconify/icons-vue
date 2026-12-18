<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y568l9bjo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="y568l9bjo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:notion-solid" /></template>
