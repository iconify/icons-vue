<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jko1lbovz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jko1lbovz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:apache-maven-logo" /></template>
