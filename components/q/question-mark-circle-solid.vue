<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jrh4b7bwz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jrh4b7bwz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:question-mark-circle-solid" /></template>
