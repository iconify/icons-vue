<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u5z5vpbau.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u5z5vpbau"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:ikea-alpstuga-humidity" /></template>
