<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u17koxbzz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u17koxbzz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:qr-code-frame" /></template>
