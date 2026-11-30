<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bryfmg42z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bryfmg42z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:alpine-linux-logo" /></template>
