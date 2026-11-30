<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c--tb7b-m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c--tb7b-m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:heroui-logo-filled" /></template>
