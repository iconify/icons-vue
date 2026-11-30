<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/adn0f_yhh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="adn0f_yhh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:message-circle" /></template>
