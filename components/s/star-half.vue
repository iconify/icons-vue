<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cobry9b-j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cobry9b-j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:star-half" /></template>
