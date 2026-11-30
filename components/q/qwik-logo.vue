<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qck1fbbfa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qck1fbbfa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:qwik-logo" /></template>
