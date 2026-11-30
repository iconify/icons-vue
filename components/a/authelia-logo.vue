<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j7ai4lb5t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j7ai4lb5t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:authelia-logo" /></template>
