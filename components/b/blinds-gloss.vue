<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mb2mbxb9v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mb2mbxb9v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:blinds-gloss" /></template>
