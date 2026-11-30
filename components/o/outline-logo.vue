<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a7rz9tbxz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a7rz9tbxz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:outline-logo" /></template>
