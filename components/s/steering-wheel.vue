<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wp3av7b_t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wp3av7b_t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:steering-wheel" /></template>
