<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s7euhcqxw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="s7euhcqxw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:judge0-wordmark" /></template>
