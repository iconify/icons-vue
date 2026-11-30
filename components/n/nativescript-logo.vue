<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o_i5h7pto.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o_i5h7pto"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:nativescript-logo" /></template>
