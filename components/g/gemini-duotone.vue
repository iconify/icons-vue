<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t2hhvs_nz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="primary t2hhvs_nz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:gemini-duotone" /></template>
