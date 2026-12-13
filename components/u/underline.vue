<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fl-woob8r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fl-woob8r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:underline" /></template>
