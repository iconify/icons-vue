<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/edttipbna.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="edttipbna"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:woman-bold" /></template>
