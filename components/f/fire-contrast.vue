<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c5f5uxb3v.css';
import '../../css/q/q6usuib9f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="c5f5uxb3v"/><path class="q6usuib9f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:fire-contrast" /></template>
