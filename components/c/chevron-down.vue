<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jwhrp88gi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jwhrp88gi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:chevron-down" /></template>
