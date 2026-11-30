<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u3x4nubmv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u3x4nubmv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:gleam-logo-filled" /></template>
