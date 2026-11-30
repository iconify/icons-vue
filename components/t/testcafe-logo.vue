<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cc4nddcvk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cc4nddcvk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:testcafe-logo" /></template>
