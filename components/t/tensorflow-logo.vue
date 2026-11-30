<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nhsq8b_ih.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nhsq8b_ih"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:tensorflow-logo" /></template>
