<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fo0a9-b4c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fo0a9-b4c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:cohere-solid" /></template>
