<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ntzshyboj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ntzshyboj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sauce-labs-logo-filled" /></template>
