<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iihnxubhb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":186,"height":174};
const content = `<path class="iihnxubhb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:retain-dark" /></template>
