<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i2j2t_b4t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="i2j2t_b4t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:firefox-wordmark" /></template>
