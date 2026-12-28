<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vq2kc0ugh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vq2kc0ugh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:book-open-text" /></template>
