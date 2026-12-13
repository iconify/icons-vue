<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/an7-r8bdy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="an7-r8bdy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:gemini-solid" /></template>
