<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wykbf5bwa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wykbf5bwa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:headphones" /></template>
