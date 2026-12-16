<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/co8b9hbob.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="co8b9hbob"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:claude" /></template>
