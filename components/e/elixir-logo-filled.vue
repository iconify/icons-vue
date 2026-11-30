<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cn5vy9pdo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cn5vy9pdo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:elixir-logo-filled" /></template>
