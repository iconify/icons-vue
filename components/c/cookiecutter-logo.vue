<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dm5ez4b9j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dm5ez4b9j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cookiecutter-logo" /></template>
