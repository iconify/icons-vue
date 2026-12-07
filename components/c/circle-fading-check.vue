<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c0fg70bun.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c0fg70bun"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:circle-fading-check" /></template>
