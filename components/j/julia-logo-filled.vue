<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cvkh0z8gq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cvkh0z8gq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:julia-logo-filled" /></template>
