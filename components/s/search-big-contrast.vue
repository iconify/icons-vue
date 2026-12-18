<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/agcsi-bjr.css';
import '../../css/v/v34c7nyie.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="agcsi-bjr"/><path class="v34c7nyie"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:search-big-contrast" /></template>
