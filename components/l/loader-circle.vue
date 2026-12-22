<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b-rd5vq8o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b-rd5vq8o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:loader-circle" /></template>
