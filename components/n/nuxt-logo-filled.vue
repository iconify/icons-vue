<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r31i2bbwe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r31i2bbwe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:nuxt-logo-filled" /></template>
