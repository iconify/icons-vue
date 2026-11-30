<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f5xzh5b3n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f5xzh5b3n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:trae-logo" /></template>
