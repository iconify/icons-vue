<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jr-fbirym.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jr-fbirym"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="struq:dollar" /></template>
