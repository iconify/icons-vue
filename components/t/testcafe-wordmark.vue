<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q8f8-6l3z.css';
import '../../css/m/m35s4eact.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="q8f8-6l3z"/><path class="m35s4eact"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:testcafe-wordmark" /></template>
