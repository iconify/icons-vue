<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a5fbxdbxs.css';
import '../../css/e/ey3mx9jwa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a5fbxdbxs"/><path class="ey3mx9jwa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:laptop-contrast" /></template>
