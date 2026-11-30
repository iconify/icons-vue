<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pfb37-byb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pfb37-byb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:nano-stores-logo-filled" /></template>
