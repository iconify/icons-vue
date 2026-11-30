<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uspjkubns.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uspjkubns"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:octopus-deploy-logo-filled" /></template>
