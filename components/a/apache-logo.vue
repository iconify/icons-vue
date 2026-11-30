<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ugpz8-0xb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ugpz8-0xb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:apache-logo" /></template>
