<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z17l45neg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z17l45neg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:arrow-left-solid" /></template>
