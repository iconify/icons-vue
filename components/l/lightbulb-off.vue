<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x8_9mubkb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x8_9mubkb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:lightbulb-off" /></template>
