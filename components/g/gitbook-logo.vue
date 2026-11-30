<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vocmwreyl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vocmwreyl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:gitbook-logo" /></template>
