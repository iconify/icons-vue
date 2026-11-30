<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ex_9bz7_r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ex_9bz7_r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:asana-logo" /></template>
