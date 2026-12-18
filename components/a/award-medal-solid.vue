<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h4zl3gp8k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="h4zl3gp8k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:award-medal-solid" /></template>
