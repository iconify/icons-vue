<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nm-4j4v3j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nm-4j4v3j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:robot-framework-logo" /></template>
