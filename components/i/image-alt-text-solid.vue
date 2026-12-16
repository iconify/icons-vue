<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dhrndfb8s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dhrndfb8s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:image-alt-text-solid" /></template>
