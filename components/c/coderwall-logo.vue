<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yxfdhqb9t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yxfdhqb9t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:coderwall-logo" /></template>
