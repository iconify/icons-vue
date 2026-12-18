<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h38vu66dl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="h38vu66dl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:toggle-on-solid" /></template>
