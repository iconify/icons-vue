<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d9qn6lbii.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d9qn6lbii"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:fire" /></template>
