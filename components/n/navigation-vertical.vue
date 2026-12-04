<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cgjp6abtz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cgjp6abtz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:navigation-vertical" /></template>
