<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d141nubij.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d141nubij"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cocoapods-logo-filled" /></template>
