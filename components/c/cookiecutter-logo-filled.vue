<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o0j0laczq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o0j0laczq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cookiecutter-logo-filled" /></template>
