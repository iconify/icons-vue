<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kv2nlwh2x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="kv2nlwh2x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:temurin" /></template>
