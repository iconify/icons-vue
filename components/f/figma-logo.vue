<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jjnm8c4se.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jjnm8c4se"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:figma-logo" /></template>
